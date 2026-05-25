# 23 · Excel Processing & Bulk Import

---

## The User Story

A user wants to create 1,000,000 customers by uploading a single Excel file.
The file has columns for name, date of birth, and NIC number.
The system should process the file, create all customers, and tell the user when it is done.

Simple to describe. Surprisingly complex to implement correctly.

This note walks through every problem you will hit and how to solve each one —
building up to a production-ready implementation step by step.

---

## Step 1 — The Naive Approach and Why It Fails

The first instinct is simple: read all rows, map them to objects, save them all.

```java
// Naive approach — do not do this
@Transactional
public void importFromExcel(MultipartFile file) throws Exception {
    Workbook workbook = new XSSFWorkbook(file.getInputStream());
    Sheet sheet = workbook.getSheetAt(0);

    List<Customer> customers = new ArrayList<>();

    for (Row row : sheet) {
        Customer customer = mapRowToCustomer(row);
        customers.add(customer);
    }

    customerRepository.saveAll(customers);  // save all 1M at once
}
```

### Problem 1 — OutOfMemoryError

`XSSFWorkbook` loads the **entire Excel file into memory** as a DOM tree.
A 1,000,000 row Excel file can be 200–500MB on disk but expands to several
**gigabytes** in memory when parsed by XSSFWorkbook.

The JVM heap runs out. The application crashes with `OutOfMemoryError`.

```
File on disk:   ~200MB
In memory:      ~3GB  ← JVM heap cannot hold this
Result:         💥 OutOfMemoryError
```

### Problem 2 — HTTP Timeout

Even if memory was not an issue, processing 1M rows takes minutes.
The HTTP connection has a timeout — the client gives up waiting long before
the server finishes. The client sees a timeout error even though the server
is still working.

### Problem 3 — All-or-Nothing Save

Calling `saveAll()` with 1M entities keeps all of them in the Persistence Context.
If row 999,999 fails validation, you have wasted all that memory and time.
There is no progress — it either all works or all fails.

These three problems need three separate solutions. Let us solve them one by one.

---

## Step 2 — Solving Memory — Streaming Excel with Apache POI

Apache POI is the standard Java library for reading Excel files. It has two modes:

```
XSSFWorkbook (DOM mode)
  → Loads entire file into memory as an object tree
  → Easy API, great for small files
  → Kills memory for large files

SAX/Streaming mode
  → Reads the file as a stream, one row at a time
  → Only a small buffer is in memory at any moment
  → More complex API
```

The streaming mode's API is complex and low-level. Fortunately, a library called
`excel-streaming-reader` wraps it with the same familiar API as `XSSFWorkbook`.

### Add the dependencies

```xml
<!-- Apache POI — core library -->
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>5.2.5</version>
</dependency>

<!-- Streaming reader — wraps POI's SAX API with a simple interface -->
<dependency>
    <groupId>com.github.pjfanning</groupId>
    <artifactId>excel-streaming-reader</artifactId>
    <version>4.0.4</version>
</dependency>
```

### Reading with the streaming reader

```java
import com.github.pjfanning.xlsx.StreamingReader;

try (InputStream is = file.getInputStream();
     Workbook workbook = StreamingReader.builder()
         .rowCacheSize(100)      // keep only 100 rows in memory at a time
         .bufferSize(4096)       // buffer size for reading from the stream
         .open(is)) {

    Sheet sheet = workbook.getSheetAt(0);

    for (Row row : sheet) {
        // process one row at a time
        // only ~100 rows are ever in memory simultaneously
    }
}
```

The `for (Row row : sheet)` loop looks identical to the DOM approach but internally
it reads rows lazily from the stream — discarding each row after it is processed.

```
DOM approach:      entire file → memory → process
Streaming approach: file → one row → process → discard → next row → process → discard
```

Memory usage goes from gigabytes to kilobytes regardless of file size.

---

## Step 3 — Solving the Save Problem — Batch Processing

Even with streaming, if you collect all rows into a list and call `saveAll()` at the end,
you have the same problem — 1M Customer objects in memory and in the Persistence Context.

The solution is to save in **batches** — process N rows, save them, clear the memory,
then process the next N rows.

```java
@Transactional
public void importFromExcel(MultipartFile file) throws Exception {
    List<Customer> batch = new ArrayList<>();
    int BATCH_SIZE = 500;
    int rowNumber = 0;

    try (InputStream is = file.getInputStream();
         Workbook workbook = StreamingReader.builder()
             .rowCacheSize(100)
             .bufferSize(4096)
             .open(is)) {

        Sheet sheet = workbook.getSheetAt(0);

        for (Row row : sheet) {
            rowNumber++;

            if (rowNumber == 1) continue;  // skip header row

            Customer customer = mapRowToCustomer(row);
            batch.add(customer);

            // When batch is full — save and clear
            if (batch.size() >= BATCH_SIZE) {
                customerRepository.saveAll(batch);
                entityManager.flush();   // push SQL to DB
                entityManager.clear();   // clear Persistence Context — release memory
                batch.clear();           // clear the list
            }
        }

        // Save the remaining rows that did not fill a complete batch
        if (!batch.isEmpty()) {
            customerRepository.saveAll(batch);
            entityManager.flush();
            entityManager.clear();
        }
    }
}
```

Memory at any point in time:

```
Streaming buffer:       ~100 rows
Current batch list:     ~500 Customer objects
Persistence Context:    ~500 entities (cleared every batch)
─────────────────────────────────────────────────────
Total:                  ~600 objects — constant, regardless of file size
```

### Why flush() before clear()?

`flush()` forces Hibernate to write all pending SQL to the database without committing
the transaction. After `flush()`, the data is in the DB but the transaction is still open.

`clear()` then detaches all entities from the Persistence Context, releasing memory.
Without `flush()` first, `clear()` would discard unsaved changes and the data would be lost.

```
batch.saveAll() → entities queued in Persistence Context
flush()         → SQL executed, data written to DB (not committed yet)
clear()         → Persistence Context emptied, memory released
batch.clear()   → List emptied, objects eligible for GC
```

### Hibernate batch insert configuration

For `saveAll()` to actually batch the SQL inserts, configure Hibernate in `application.yml`:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true # group inserts by entity type for better batching
        order_updates: true
        generate_statistics: false
```

Without this, `saveAll()` still runs one INSERT per entity — just in one method call.
With `batch_size: 50`, Hibernate sends 50 INSERTs in a single DB round trip.

---

## Step 4 — Solving the Timeout Problem — Async Processing

Processing 1M rows takes time — potentially 5–15 minutes depending on hardware.
No HTTP client will wait that long. The connection times out.

The solution is to **decouple the HTTP request from the processing work**:

1. Accept the file and return a response immediately
2. Process the file in a background thread
3. Let the client poll for the result or check a status endpoint

### Enable async support

```java
@SpringBootApplication
@EnableAsync   // enable Spring's async processing
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

### Make the import method async

```java
@Service
public class BulkImportService {

    @Async   // runs in a separate thread from Spring's task executor
    public CompletableFuture<ImportResult> importFromExcel(MultipartFile file) {
        // This method returns immediately to the caller
        // The actual work runs in a background thread

        ImportResult result = new ImportResult();

        try {
            // ... streaming and batch processing ...
            result.setSuccessCount(successCount);
            result.setFailureCount(failureCount);
            result.setStatus("COMPLETED");
        } catch (Exception e) {
            result.setStatus("FAILED");
            result.setErrorMessage(e.getMessage());
        }

        return CompletableFuture.completedFuture(result);
    }
}
```

### Controller — return job ID immediately

```java
@PostMapping("/import")
public ResponseEntity<ApiResponse<String>> importCustomers(
        @RequestParam("file") MultipartFile file) {

    validateFile(file);

    // Generate a unique job ID
    String jobId = UUID.randomUUID().toString();

    // Store the file and start processing in background
    bulkImportService.importFromExcel(jobId, file);

    // Return immediately — do not wait for processing to finish
    return ResponseEntity
            .status(HttpStatus.ACCEPTED)   // 202 Accepted — work started but not done
            .body(ApiResponse.success("Import started. Job ID: " + jobId));
}

// Status endpoint — client polls this to check progress
@GetMapping("/import/{jobId}/status")
public ResponseEntity<ApiResponse<ImportStatusDTO>> getImportStatus(
        @PathVariable String jobId) {
    ImportStatusDTO status = bulkImportService.getStatus(jobId);
    return ResponseEntity.ok(ApiResponse.success(status));
}
```

The client flow:

```
1. POST /api/customers/import → 202 Accepted { jobId: "abc-123" }
2. GET  /api/customers/import/abc-123/status → { status: "PROCESSING", progress: 45% }
3. GET  /api/customers/import/abc-123/status → { status: "COMPLETED", success: 998000, failed: 2000 }
```

### Tracking progress

```java
// Simple in-memory progress tracker
@Component
public class ImportProgressTracker {

    // In production, use Redis or a DB table for distributed environments
    private final Map<String, ImportStatusDTO> statusMap = new ConcurrentHashMap<>();

    public void update(String jobId, int processed, int total, String status) {
        ImportStatusDTO dto = new ImportStatusDTO();
        dto.setJobId(jobId);
        dto.setProcessed(processed);
        dto.setTotal(total);
        dto.setProgressPercent((int) ((processed * 100.0) / total));
        dto.setStatus(status);
        statusMap.put(jobId, dto);
    }

    public ImportStatusDTO get(String jobId) {
        return statusMap.getOrDefault(jobId, null);
    }
}
```

```java
@Async
public CompletableFuture<ImportResult> importFromExcel(String jobId, MultipartFile file) {
    int totalRows = 0;
    int processedRows = 0;

    progressTracker.update(jobId, 0, 0, "PROCESSING");

    // ... streaming loop ...

    for (Row row : sheet) {
        totalRows++;
        // process row
        processedRows++;

        // Update progress every 1000 rows
        if (processedRows % 1000 == 0) {
            progressTracker.update(jobId, processedRows, totalRows, "PROCESSING");
        }
    }

    progressTracker.update(jobId, processedRows, totalRows, "COMPLETED");
    return CompletableFuture.completedFuture(result);
}
```

---

## Step 5 — Handling Bad Rows

With 1M rows, some will inevitably be invalid — missing name, bad date format, duplicate NIC.

Two strategies:

**Fail fast** — stop on the first bad row, roll back everything.
Good for smaller imports where data quality is guaranteed.

**Skip and report** — skip bad rows, continue processing, report failures at the end.
Better for large imports where a few bad rows should not cancel everything.

```java
@Async
public CompletableFuture<ImportResult> importFromExcel(String jobId, MultipartFile file) {
    List<Customer> batch = new ArrayList<>();
    List<String> errors = new ArrayList<>();
    int successCount = 0;
    int rowNumber = 0;

    try (InputStream is = file.getInputStream();
         Workbook workbook = StreamingReader.builder().rowCacheSize(100).open(is)) {

        Sheet sheet = workbook.getSheetAt(0);

        for (Row row : sheet) {
            rowNumber++;
            if (rowNumber == 1) continue;  // skip header

            try {
                Customer customer = mapRowToCustomer(row);
                validateCustomer(customer);   // throw if invalid
                batch.add(customer);
                successCount++;
            } catch (Exception e) {
                // Skip bad row — record the error with row number
                errors.add("Row " + rowNumber + ": " + e.getMessage());
                continue;
            }

            if (batch.size() >= BATCH_SIZE) {
                saveBatch(batch);
            }
        }

        if (!batch.isEmpty()) saveBatch(batch);
    }

    ImportResult result = new ImportResult();
    result.setSuccessCount(successCount);
    result.setFailureCount(errors.size());
    result.setErrors(errors);  // send first N errors back to user
    return CompletableFuture.completedFuture(result);
}
```

---

## Step 6 — Reading Cell Values Safely

Excel cells have types — string, numeric, date, boolean, formula, blank.
Reading the wrong type throws an exception.

```java
private Customer mapRowToCustomer(Row row) {
    Customer customer = new Customer();

    // Name — column 0
    customer.setName(getStringCellValue(row, 0));

    // Date of birth — column 1
    customer.setDateOfBirth(getDateCellValue(row, 1));

    // NIC — column 2
    customer.setNicNumber(getStringCellValue(row, 2));

    return customer;
}

private String getStringCellValue(Row row, int columnIndex) {
    Cell cell = row.getCell(columnIndex);
    if (cell == null) return null;

    // Force the cell to return its value as a String regardless of type
    cell.setCellType(CellType.STRING);
    String value = cell.getStringCellValue();
    return (value != null && !value.isBlank()) ? value.trim() : null;
}

private LocalDate getDateCellValue(Row row, int columnIndex) {
    Cell cell = row.getCell(columnIndex);
    if (cell == null) return null;

    // Excel stores dates as numeric values internally
    if (cell.getCellType() == CellType.NUMERIC && DateUtil.isCellDateFormatted(cell)) {
        return cell.getLocalDateTimeCellValue().toLocalDate();
    }

    // Handle date stored as string (e.g. "1990-01-15")
    if (cell.getCellType() == CellType.STRING) {
        try {
            return LocalDate.parse(cell.getStringCellValue().trim());
        } catch (Exception e) {
            throw new InvalidFileException("Invalid date format in column " + columnIndex);
        }
    }

    return null;
}
```

---

## The Complete Implementation

Putting it all together:

```java
@Service
@Slf4j
public class BulkImportService {

    private static final int BATCH_SIZE = 500;

    private final CustomerRepository customerRepository;
    private final ImportProgressTracker progressTracker;

    @PersistenceContext
    private EntityManager entityManager;

    public BulkImportService(CustomerRepository customerRepository,
                             ImportProgressTracker progressTracker) {
        this.customerRepository = customerRepository;
        this.progressTracker = progressTracker;
    }

    // Controller calls this — returns immediately
    @Async
    @Transactional
    public CompletableFuture<ImportResult> importFromExcel(String jobId, MultipartFile file) {
        log.info("Starting bulk import for job {}", jobId);
        progressTracker.update(jobId, 0, 0, "PROCESSING");

        List<Customer> batch = new ArrayList<>();
        List<String> errors = new ArrayList<>();
        int successCount = 0;
        int rowNumber = 0;

        try (InputStream is = file.getInputStream();
             Workbook workbook = StreamingReader.builder()
                 .rowCacheSize(100)
                 .bufferSize(4096)
                 .open(is)) {

            Sheet sheet = workbook.getSheetAt(0);

            for (Row row : sheet) {
                rowNumber++;
                if (rowNumber == 1) continue;  // skip header row

                try {
                    Customer customer = mapRowToCustomer(row);
                    batch.add(customer);
                    successCount++;
                } catch (Exception e) {
                    errors.add("Row " + rowNumber + ": " + e.getMessage());
                }

                // Save batch when full
                if (batch.size() >= BATCH_SIZE) {
                    saveBatch(batch);
                    batch.clear();

                    // Update progress every batch
                    progressTracker.update(jobId, successCount,
                        successCount + errors.size(), "PROCESSING");
                    log.info("Job {}: processed {} rows", jobId, successCount);
                }
            }

            // Save remaining rows
            if (!batch.isEmpty()) {
                saveBatch(batch);
            }

        } catch (IOException e) {
            log.error("Failed to process file for job {}", jobId, e);
            progressTracker.update(jobId, successCount, rowNumber, "FAILED");
            throw new InvalidFileException("Could not process file: " + e.getMessage());
        }

        ImportResult result = new ImportResult(successCount, errors.size(), errors);
        progressTracker.update(jobId, successCount,
            successCount + errors.size(), "COMPLETED");

        log.info("Job {} completed — success: {}, failed: {}",
            jobId, successCount, errors.size());

        return CompletableFuture.completedFuture(result);
    }

    private void saveBatch(List<Customer> batch) {
        customerRepository.saveAll(batch);
        entityManager.flush();
        entityManager.clear();
    }

    private Customer mapRowToCustomer(Row row) {
        String name = getStringCellValue(row, 0);
        LocalDate dob = getDateCellValue(row, 1);
        String nic = getStringCellValue(row, 2);

        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("Name is required");
        }
        if (dob == null) {
            throw new IllegalArgumentException("Date of birth is required");
        }
        if (nic == null || nic.isBlank()) {
            throw new IllegalArgumentException("NIC is required");
        }

        Customer customer = new Customer();
        customer.setName(name);
        customer.setDateOfBirth(dob);
        customer.setNicNumber(nic);
        return customer;
    }

    private String getStringCellValue(Row row, int col) {
        Cell cell = row.getCell(col);
        if (cell == null) return null;
        cell.setCellType(CellType.STRING);
        String value = cell.getStringCellValue();
        return (value != null && !value.isBlank()) ? value.trim() : null;
    }

    private LocalDate getDateCellValue(Row row, int col) {
        Cell cell = row.getCell(col);
        if (cell == null) return null;
        if (cell.getCellType() == CellType.NUMERIC && DateUtil.isCellDateFormatted(cell)) {
            return cell.getLocalDateTimeCellValue().toLocalDate();
        }
        if (cell.getCellType() == CellType.STRING) {
            try {
                return LocalDate.parse(cell.getStringCellValue().trim());
            } catch (Exception e) {
                throw new IllegalArgumentException("Invalid date format");
            }
        }
        return null;
    }
}
```

---

## The Full Picture — Problems and Solutions

```
Problem                          Solution
──────────────────────────────────────────────────────────────────
OutOfMemoryError (file too big)  StreamingReader — one row at a time
OutOfMemoryError (batch too big) flush() + clear() every N rows
HTTP timeout                     @Async — process in background, return 202
All-or-nothing failure           Skip bad rows, collect errors, report at end
Slow DB inserts                  Hibernate batch_size + saveAll() in chunks
No visibility into progress      Progress tracker + polling status endpoint
```

---

## Configuration Summary

```yaml
# application.yml
spring:
  servlet:
    multipart:
      max-file-size: 500MB
      max-request-size: 500MB
      file-size-threshold: 2KB

  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true

# Thread pool for @Async
spring:
  task:
    execution:
      pool:
        core-size: 2         # threads always available for async tasks
        max-size: 5          # max threads under load
        queue-capacity: 10   # tasks queued when all threads are busy
```
