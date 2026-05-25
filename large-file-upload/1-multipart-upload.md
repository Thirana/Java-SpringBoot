# 22 · File Upload & Multipart Handling

---

## How File Upload Works in HTTP

When a browser or client sends a file to a server, it uses a special content type
called `multipart/form-data`. Unlike a regular JSON request that has one body,
a multipart request splits the body into multiple **parts** — each part can be
a text field or a file.

```
POST /api/customers/import
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="customers.xlsx"
Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet

[binary file bytes here]
------WebKitFormBoundary--
```

Spring Boot handles all of this parsing automatically. You just declare a
`MultipartFile` parameter in your controller method.

---

## MultipartFile — Receiving a File in Spring Boot

`MultipartFile` is Spring's abstraction over an uploaded file. It gives you access
to the file's content, name, size, and content type.

```java
@RestController
@RequestMapping("/api/customers")
public class CustomerController {

    private final BulkImportService bulkImportService;

    public CustomerController(BulkImportService bulkImportService) {
        this.bulkImportService = bulkImportService;
    }

    @PostMapping("/import")
    public ResponseEntity<ApiResponse<String>> importCustomers(
            @RequestParam("file") MultipartFile file) {

        bulkImportService.importFromExcel(file);
        return ResponseEntity.ok(ApiResponse.success("Import completed"));
    }
}
```

`@RequestParam("file")` matches the field name in the multipart request.
The name must match what the client sends — `"file"` is the conventional name.

### What MultipartFile gives you

```java
file.getOriginalFilename()   // "customers.xlsx"
file.getContentType()        // "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
file.getSize()               // file size in bytes
file.isEmpty()               // true if no file was uploaded or file is empty
file.getBytes()              // byte[] — entire file in memory (avoid for large files)
file.getInputStream()        // InputStream — streaming access (use this for large files)
```

Always use `getInputStream()` for Excel processing — never `getBytes()`.
`getBytes()` loads the entire file into memory at once.

---

## Validating the Uploaded File

Validate before passing to the service layer.

```java
@PostMapping("/import")
public ResponseEntity<ApiResponse<String>> importCustomers(
        @RequestParam("file") MultipartFile file) {

    // Check file is not empty
    if (file.isEmpty()) {
        throw new InvalidFileException("Please upload a file");
    }

    // Check file extension
    String filename = file.getOriginalFilename();
    if (filename == null || !filename.toLowerCase().endsWith(".xlsx")) {
        throw new InvalidFileException("Only .xlsx files are supported");
    }

    // Check content type
    String contentType = file.getContentType();
    if (contentType == null || !contentType.equals(
            "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet")) {
        throw new InvalidFileException("Invalid file type");
    }

    bulkImportService.importFromExcel(file);
    return ResponseEntity.ok(ApiResponse.success("Import started"));
}
```

---

## application.yml — Configuring File Size Limits

Spring Boot has a default max file size of 1MB. You must increase this for large files.

```yaml
spring:
  servlet:
    multipart:
      enabled: true
      max-file-size: 500MB # max size of a single uploaded file
      max-request-size: 500MB # max size of the entire multipart request
      file-size-threshold:
        2KB # files larger than this are written to disk
        # instead of kept in memory during upload
```

`file-size-threshold` is important for large files — it tells Spring to stream
the file to a temp file on disk rather than buffering it in memory during the upload.

---

## Passing the File to the Service

Pass `MultipartFile` directly to the service. Do not read the bytes in the controller.

```java
// Controller — thin, just validates and delegates
@PostMapping("/import")
public ResponseEntity<ApiResponse<String>> importCustomers(
        @RequestParam("file") MultipartFile file) {
    validateFile(file);
    bulkImportService.importFromExcel(file);
    return ResponseEntity.ok(ApiResponse.success("Import completed"));
}

// Service — handles the processing
@Service
public class BulkImportService {

    public void importFromExcel(MultipartFile file) {
        try (InputStream inputStream = file.getInputStream()) {
            // process the stream — covered in note 23
        } catch (IOException e) {
            throw new InvalidFileException("Could not read file: " + e.getMessage());
        }
    }
}
```

The `try-with-resources` ensures the `InputStream` is closed after processing
even if an exception is thrown.

---

## Multiple Files

If you need to accept multiple files in one request:

```java
@PostMapping("/import/batch")
public ResponseEntity<ApiResponse<String>> importMultiple(
        @RequestParam("files") List<MultipartFile> files) {

    files.forEach(this::validateFile);
    files.forEach(bulkImportService::importFromExcel);
    return ResponseEntity.ok(ApiResponse.success("All files imported"));
}
```

---

## Frontend Integration — How to Send the File

For reference — how the React frontend should send the file using Axios:z

```javascript
const formData = new FormData();
formData.append("file", selectedFile); // 'file' must match @RequestParam name

axios.post("/api/customers/import", formData, {
  headers: {
    "Content-Type": "multipart/form-data",
  },
  onUploadProgress: (progressEvent) => {
    const percent = Math.round(
      (progressEvent.loaded * 100) / progressEvent.total,
    );
    setUploadProgress(percent);
  },
});
```
