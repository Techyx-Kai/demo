# SharePoint Log Upload Controller — Implementation Guide

## 1. Purpose

Implement a simple REST trigger that uploads the application's log file to SharePoint.

The API must not require any request parameters or request body. The application already knows which log file to upload and where the file belongs in SharePoint.

The upload service must support both small and large files.

The upload workflow must also check whether the target file already exists in SharePoint. If it exists, the existing delete service should be reused before uploading the new file.

The resulting API is:

```http
POST   /api/sharepoint/upload/log
DELETE /api/sharepoint/upload/log
```

---

## 2. Existing Project Structure

The implementation must follow the existing project structure rather than introducing a new SharePoint-specific package hierarchy. The controller is named `SharePointController` and is located directly under `com.aia.controller`.

Current structure:

```text
src
└── main
    └── java
        └── com.aia
            ├── config
            ├── controller
            │   └── agent
            ├── dao
            ├── event
            ├── exception
            ├── filter
            ├── framework
            ├── model
            ├── response
            ├── service
            ├── util
            └── CreditControlApiApplication.java
```

Recommended additions:

```text
com.aia
├── controller
│   ├── agent
│   └── SharePointController.java
│
├── service
│   ├── SharePointUploadService.java
│   ├── SharePointUploadServiceImpl.java
│   ├── SharePointDeleteService.java
│   └── ...
│
├── config
│   └── SharePointUploadProperties.java
│
├── model
│   └── ...
│
├── exception
│   └── ...
│
└── ...
```

Do not create:

```text
controller/sharepoint/
service/sharepoint/
dao/sharepoint/
```

unless the existing codebase already uses that convention.

---

# 3. API Design

## 3.0 Controller Base Path

The controller must use:

```java
@RequestMapping("/api/sharepoint")
```

The upload and delete operations are exposed below that base path:

```text
POST   /api/sharepoint/upload/log
DELETE /api/sharepoint/upload/log
```

The controller class is:

```text
com.aia.controller.SharePointController
```


## 3.1 Upload Log

```http
POST /api/sharepoint/upload/log
```

### Request

No request parameters.

No request body.

Example:

```http
POST /api/sharepoint/upload/log
```

The endpoint means:

> Trigger the upload of the application's current log file to SharePoint.

The caller does not provide:

- File name
- File path
- File size
- SharePoint folder
- Upload type
- Chunk size
- SharePoint URL
- Authentication information

All of these are application concerns.

---

## 3.2 Delete Log

```http
DELETE /api/sharepoint/upload/log
```

This independently triggers deletion of the configured log file from SharePoint.

No request parameters or request body are required.

---

# 4. Why the Controller Has No Parameters

The log file being uploaded is an application-owned resource.

There is no business requirement for the caller to specify which log file should be uploaded.

Therefore, avoid APIs such as:

```http
POST /api/sharepoint/upload/log?fileName=application.log
```

or:

```json
{
  "fileName": "application.log",
  "uploadType": "large"
}
```

The service should determine these details internally.

This makes the API:

- Simple
- Less error-prone
- Easier to secure
- Easier to maintain
- Independent of the SharePoint implementation

---

# 5. Overall Architecture

The implementation should follow this flow:

```text
                         Client
                           |
                           | POST /api/sharepoint/upload/log
                           v
              SharePointController
                           |
                           v
                SharePointUploadService
                           |
                           v
                  Locate Log File
                           |
                           v
                 Validate Local File
                           |
                           v
             Find Existing SharePoint File
                           |
                  +--------+--------+
                  |                 |
                Found            Not Found
                  |                 |
                  v                 |
             Delete Existing       |
                  |                 |
                  +--------+--------+
                           |
                           v
                    Determine Size
                           |
                  +--------+--------+
                  |                 |
                Small             Large
                  |                 |
                  v                 v
           Small File Upload   Large File Upload
                  |                 |
                  +--------+--------+
                           |
                           v
                       SharePoint
```

---

# 6. Responsibility Separation

## 6.1 Controller

`SharePointController`

Responsible for:

- REST endpoint definition.
- Triggering the service.
- Returning the HTTP response.

It must not contain:

- SharePoint API calls.
- File size decisions.
- File deletion logic.
- File upload logic.
- Chunking logic.
- Authentication logic.

---

## 6.2 Upload Service

`SharePointUploadService`

Responsible for the upload workflow:

1. Obtain the log file.
2. Validate the file.
3. Determine the SharePoint target.
4. Find the existing target file.
5. Delete the existing file when required.
6. Determine small/large upload.
7. Execute the appropriate upload.
8. Log the outcome.

---

## 6.3 Delete Service

`SharePointDeleteService`

Responsible for deleting the target SharePoint log file.

If this service already exists, reuse it.

Do not duplicate its SharePoint deletion implementation inside the upload service.

---

## 6.4 SharePoint Integration

The SharePoint-specific implementation should be isolated behind the existing SharePoint service/client abstraction if one already exists.

If no abstraction exists, introduce one only where it provides a clear boundary around SharePoint API interaction.

---

# 7. Controller Implementation

Create:

```text
src/main/java/com/aia/controller/SharePointController.java
```

Recommended implementation:

```java
@RestController
@RequestMapping("/api/sharepoint")
public class SharePointController {

    private final SharePointUploadService sharePointUploadService;
    private final SharePointDeleteService sharePointDeleteService;

    public SharePointController(
            SharePointUploadService sharePointUploadService,
            SharePointDeleteService sharePointDeleteService) {
        this.sharePointUploadService = sharePointUploadService;
        this.sharePointDeleteService = sharePointDeleteService;
    }

    @PostMapping("/upload/log")
    public ResponseEntity<Void> uploadLog() {

        sharePointUploadService.uploadLog();

        return ResponseEntity.ok().build();
    }

    @DeleteMapping("/upload/log")
    public ResponseEntity<Void> deleteLog() {

        sharePointDeleteService.deleteLog();

        return ResponseEntity.ok().build();
    }
}
```

Follow the existing project's constructor-injection and response conventions if they differ.

---

# 8. Controller Rules

Keep the controller thin.

Good:

```java
@PostMapping("/upload/log")
public ResponseEntity<Void> uploadLog() {
    sharePointUploadService.uploadLog();
    return ResponseEntity.ok().build();
}
```

Avoid:

```java
@PostMapping("/upload/log")
public ResponseEntity<Void> uploadLog() {

    Path file = Paths.get(...);

    if (Files.size(file) > ...) {
        // large upload
    } else {
        // small upload
    }

    // SharePoint API
}
```

The second approach puts business and integration logic into the controller and should not be used.

---

# 9. Upload Service Contract

Create:

```text
src/main/java/com/aia/service/SharePointUploadService.java
```

Recommended:

```java
public interface SharePointUploadService {

    void uploadLog();
}
```

The method intentionally has no parameters.

---

# 10. Upload Service Implementation

Create:

```text
src/main/java/com/aia/service/SharePointUploadServiceImpl.java
```

Recommended high-level implementation:

```java
@Service
public class SharePointUploadServiceImpl
        implements SharePointUploadService {

    private final LogFileProvider logFileProvider;
    private final SharePointDeleteService sharePointDeleteService;
    private final SharePointClient sharePointClient;
    private final SharePointUploadProperties properties;

    public SharePointUploadServiceImpl(
            LogFileProvider logFileProvider,
            SharePointDeleteService sharePointDeleteService,
            SharePointClient sharePointClient,
            SharePointUploadProperties properties) {
        this.logFileProvider = logFileProvider;
        this.sharePointDeleteService = sharePointDeleteService;
        this.sharePointClient = sharePointClient;
        this.properties = properties;
    }

    @Override
    public void uploadLog() {

        Path logFile = logFileProvider.getLogFile();

        validateLogFile(logFile);

        String fileName = logFile.getFileName().toString();

        SharePointFile existingFile =
                sharePointClient.findFile(fileName);

        if (existingFile != null) {
            sharePointDeleteService.delete(existingFile);
        }

        if (isLargeFile(logFile)) {
            sharePointClient.uploadLargeFile(logFile);
        } else {
            sharePointClient.uploadSmallFile(logFile);
        }
    }

    private boolean isLargeFile(Path file) {
        // Compare file size with configured threshold.
        return false;
    }

    private void validateLogFile(Path file) {
        // Validate existence, readability and regular-file status.
    }
}
```

The exact types and method names should be adapted to the existing SharePoint and file-handling implementation.

---

# 11. Locate the Log File

The service should obtain the log file from the application's configured log location.

Recommended abstraction:

```java
public interface LogFileProvider {

    Path getLogFile();
}
```

If the project already has a utility/service that identifies the current log file, reuse it.

Do not introduce a second log-file discovery mechanism unnecessarily.

---

# 12. Validate the Local File

Before communicating with SharePoint, validate the local file.

At minimum check:

```text
File exists
File is a regular file
File is readable
File size can be determined
```

Conceptually:

```java
private void validateLogFile(Path file) {

    if (file == null) {
        throw new SharePointUploadException(
                "Log file could not be resolved");
    }

    if (!Files.exists(file)) {
        throw new SharePointUploadException(
                "Log file does not exist");
    }

    if (!Files.isRegularFile(file)) {
        throw new SharePointUploadException(
                "Log path is not a regular file");
    }

    if (!Files.isReadable(file)) {
        throw new SharePointUploadException(
                "Log file is not readable");
    }
}
```

Use the project's existing exception conventions.

---

# 13. Find Existing SharePoint File

Before uploading, determine whether the target file already exists.

Conceptually:

```java
SharePointFile existingFile =
        sharePointClient.findFile(fileName);
```

The find operation should use:

- Configured SharePoint site.
- Configured SharePoint folder.
- Target log-file name.

The caller should not provide these values.

---

# 14. Existing File Handling

If the target file exists:

```text
Find Existing File
        |
        v
     Found
        |
        v
Delete Existing File
        |
        v
      Upload
```

Use the existing delete service.

For example:

```java
if (existingFile != null) {
    sharePointDeleteService.delete(existingFile);
}
```

The exact method should follow the existing delete service API.

---

# 15. File Does Not Exist

If the target does not exist:

```text
Find Existing File
        |
        v
    Not Found
        |
        v
      Upload
```

No delete operation is required.

---

# 16. Small File Upload

The service should automatically select the normal upload mechanism for small files.

```text
Local Log File
      |
      v
File Size < Threshold
      |
      v
Small File Upload
      |
      v
SharePoint
```

Example abstraction:

```java
sharePointClient.uploadSmallFile(logFile);
```

The implementation should use the appropriate SharePoint API for normal-sized files.

---

# 17. Large File Upload

Large files should use the SharePoint large-file mechanism.

```text
Local Log File
      |
      v
File Size >= Threshold
      |
      v
Large File Upload
      |
      v
Upload Session / Chunking
      |
      v
SharePoint
```

Example abstraction:

```java
sharePointClient.uploadLargeFile(logFile);
```

The large-file implementation may need to handle:

- Upload-session creation.
- Chunking.
- Chunk ordering/position.
- Completion.
- Retry.
- Partial-upload cleanup.

These concerns must remain below the controller layer.

---

# 18. File Size Threshold

Make the threshold configurable.

Example:

```yaml
sharepoint:
  upload:
    large-file-threshold: 10MB
```

Do not hard-code:

```java
if (fileSize > 10 * 1024 * 1024)
```

inside the controller or service.

Prefer a configuration property:

```java
@ConfigurationProperties(prefix = "sharepoint.upload")
public class SharePointUploadProperties {

    private DataSize largeFileThreshold;

    public DataSize getLargeFileThreshold() {
        return largeFileThreshold;
    }

    public void setLargeFileThreshold(DataSize largeFileThreshold) {
        this.largeFileThreshold = largeFileThreshold;
    }
}
```

Use the project's existing configuration style where applicable.

---

# 19. Boundary Condition

Define the threshold explicitly.

Recommended:

```text
file size < threshold  -> small upload
file size >= threshold -> large upload
```

For a 10 MB threshold:

```text
9.99 MB  -> Small
10 MB    -> Large
10.01 MB -> Large
```

Unit tests must cover this boundary.

---

# 20. SharePoint Client Abstraction

If the project does not already have an appropriate abstraction, define a minimal interface.

```java
public interface SharePointClient {

    SharePointFile findFile(String fileName);

    void uploadSmallFile(Path file);

    void uploadLargeFile(Path file);

    void deleteFile(SharePointFile file);
}
```

However, if the existing project already has SharePoint methods/services, reuse them rather than introducing duplicate abstractions.

The goal is not to create additional layers for their own sake.

---

# 21. Delete Service

The existing delete service should remain independently callable.

Example:

```java
public interface SharePointDeleteService {

    void deleteLog();

    void delete(SharePointFile file);
}
```

Only expose `delete(SharePointFile file)` if it is actually useful to the existing design.

The upload workflow can then reuse the same deletion logic:

```java
if (existingFile != null) {
    sharePointDeleteService.delete(existingFile);
}
```

This avoids:

```text
Upload Service
    └── Duplicate SharePoint delete implementation

Delete Service
    └── Another SharePoint delete implementation
```

which creates maintenance problems.

---

# 22. Delete Endpoint

The DELETE endpoint remains:

```http
DELETE /api/sharepoint/upload/log
```

Controller:

```java
@DeleteMapping("/upload/log")
public ResponseEntity<Void> deleteLog() {

    sharePointDeleteService.deleteLog();

    return ResponseEntity.ok().build();
}
```

The delete service should determine the configured target file.

---

# 23. Delete Idempotency

Prefer the following behaviour:

```text
DELETE
  |
  v
Find file
  |
  +-- Found ------> Delete
  |
  +-- Not Found --> Complete successfully
```

Repeated DELETE requests should not normally fail simply because the file has already been removed.

Follow the application's existing API semantics if a different contract is already established.

---

# 24. Upload Replacement Semantics

The intended upload flow is:

```text
POST /api/sharepoint/upload/log
            |
            v
     Find Existing File
            |
       +----+----+
       |         |
     Found     Not Found
       |         |
       v         |
     Delete      |
       |         |
       +----+----+
            |
            v
          Upload
```

This provides a replace-style operation.

After successful completion, SharePoint should contain the current application log file.

---

# 25. Important Partial-Failure Consideration

The sequence:

```text
Find
  |
Delete
  |
Upload
```

is not a transaction.

The following can happen:

```text
Find    SUCCESS
Delete  SUCCESS
Upload  FAILURE
```

The old file has then been deleted but the new file has not been uploaded.

This risk must be considered during implementation.

If the SharePoint API supports reliable overwrite/replacement semantics, consider whether direct overwrite is safer than:

```text
delete -> upload
```

However, if the business requirement explicitly requires deletion before upload, retain the required workflow and implement appropriate retry/recovery behaviour.

---

# 26. Exception Handling

The controller should rely on the project's centralized exception handling.

Avoid broad controller-level exception handling:

```java
try {
    sharePointUploadService.uploadLog();
} catch (Exception e) {
    ...
}
```

unless there is a specific controller-level translation requirement.

Prefer:

```java
@PostMapping("/upload/log")
public ResponseEntity<Void> uploadLog() {

    sharePointUploadService.uploadLog();

    return ResponseEntity.ok().build();
}
```

The service should throw the project's appropriate application exceptions.

---

# 27. Exception Categories

Consider separate handling for:

### Local file errors

- File not found.
- File unreadable.
- File cannot be accessed.
- Invalid file path.

### SharePoint lookup errors

- Authentication failure.
- Authorization failure.
- Network failure.
- API failure.

### SharePoint delete errors

- Delete request failure.
- Permission failure.
- Network failure.

### Upload errors

- Small-file upload failure.
- Large-file session failure.
- Chunk failure.
- Completion failure.

The exact exception hierarchy should follow the existing project.

---

# 28. Logging

The upload service should log meaningful operational events.

Example:

```text
INFO  Starting SharePoint log upload
INFO  Log file identified
INFO  Checking existing SharePoint file
INFO  Existing SharePoint file found
INFO  Existing SharePoint file deleted
INFO  Log file size: 8 MB
INFO  Using small-file upload
INFO  SharePoint log upload completed successfully
```

Large-file example:

```text
INFO  Starting SharePoint log upload
INFO  Log file identified
INFO  Checking existing SharePoint file
INFO  Existing SharePoint file found
INFO  Existing SharePoint file deleted
INFO  Log file size: 250 MB
INFO  Using large-file upload
INFO  SharePoint log upload completed successfully
```

Do not log:

- Access tokens.
- Client secrets.
- Passwords.
- Authorization headers.
- Full file contents.
- Sensitive SharePoint credentials.

---

# 29. Error Logging

A failure should contain enough information for troubleshooting without exposing secrets.

Example:

```text
ERROR SharePoint log upload failed
ERROR File: application.log
ERROR Upload type: LARGE_FILE
ERROR Reason: <sanitized reason>
```

Do not expose sensitive exception details directly to the API consumer unless the existing API standard explicitly requires them.

---

# 30. Concurrency

Because the API has no parameters, multiple requests can operate on the same file.

Example:

```text
Request A
    |
    +--> Find
    +--> Delete
    +--> Upload

Request B
    |
    +--> Find
    +--> Delete
    +--> Upload
```

This can create race conditions.

The implementation should determine whether concurrent uploads are acceptable.

If only one upload should run at a time, concurrency control is required.

---

# 31. AKS / Multiple Replica Consideration

If the application runs multiple AKS replicas:

```text
                    Request
                       |
              +--------+--------+
              |                 |
            Pod 1             Pod 2
              |                 |
           Upload              Upload
```

A local JVM lock does not protect the other pod.

For example, these only protect a single JVM:

```java
synchronized
```

or:

```java
ReentrantLock
```

If duplicate execution is not acceptable, use an appropriate distributed coordination mechanism or make the operation safely idempotent.

This decision should be based on the application's actual deployment and operational requirements.

---

# 32. Security

The endpoint should follow the application's existing security model.

Do not introduce a separate authentication mechanism unless required.

The endpoint should not accept SharePoint credentials.

Do not expose:

```text
clientId
clientSecret
accessToken
siteUrl
```

as request parameters.

These should remain application configuration/secrets.

---

# 33. Configuration

Environment-specific values should be externalized.

Example:

```yaml
sharepoint:
  site-url: ${SHAREPOINT_SITE_URL}
  log-folder: ${SHAREPOINT_LOG_FOLDER}
  upload:
    large-file-threshold: ${SHAREPOINT_LARGE_FILE_THRESHOLD:10MB}
```

Use the project's existing configuration and secret-management approach.

Do not commit secrets to source control.

---

# 34. Testing Strategy

Testing should cover the controller, upload service, delete service, and SharePoint integration boundary.

---

## 34.1 Controller Test — Upload

Request:

```http
POST /api/sharepoint/upload/log
```

Verify:

```text
HTTP 200
```

and:

```text
SharePointUploadService.uploadLog()
```

is invoked once.

Example:

```java
@Test
void shouldTriggerLogUpload() {

    mockMvc.perform(post("/api/sharepoint/upload/log"))
           .andExpect(status().isOk());

    verify(sharePointUploadService).uploadLog();
}
```

---

## 34.2 Controller Test — Delete

Request:

```http
DELETE /api/sharepoint/upload/log
```

Verify:

```text
HTTP 200
```

and:

```text
SharePointDeleteService.deleteLog()
```

is invoked once.

---

# 35. Upload Service Tests

## Test 1 — Small File, No Existing File

```text
Local file exists
        |
        v
Find SharePoint file
        |
        v
Not found
        |
        v
Small file
        |
        v
Small upload
```

Verify:

- Find is called.
- Delete is not called.
- Small upload is called.
- Large upload is not called.

---

## Test 2 — Small File, Existing File

```text
Local file exists
        |
        v
Find SharePoint file
        |
        v
Found
        |
        v
Delete
        |
        v
Small upload
```

Verify:

- Find is called.
- Delete is called.
- Small upload is called.
- Large upload is not called.

---

## Test 3 — Large File, No Existing File

```text
Local file exists
        |
        v
Find SharePoint file
        |
        v
Not found
        |
        v
Large file
        |
        v
Large upload
```

Verify:

- Find is called.
- Delete is not called.
- Large upload is called.
- Small upload is not called.

---

## Test 4 — Large File, Existing File

```text
Local file exists
        |
        v
Find SharePoint file
        |
        v
Found
        |
        v
Delete
        |
        v
Large upload
```

Verify:

- Find is called.
- Delete is called.
- Large upload is called.
- Small upload is not called.

---

## Test 5 — File Does Not Exist

Verify:

- Appropriate exception is thrown.
- SharePoint find/upload is not called if validation happens first.

---

## Test 6 — File Not Readable

Verify:

- Appropriate exception is thrown.
- Upload is not attempted.

---

## Test 7 — SharePoint Find Failure

Verify:

- Exception is propagated.
- Delete is not attempted.
- Upload is not attempted.

---

## Test 8 — Delete Failure

Verify:

- Exception is propagated.
- Upload is not attempted.

---

## Test 9 — Small/Large Boundary

If threshold is 10 MB:

```text
9.99 MB -> Small
10 MB   -> Large
10.01 MB -> Large
```

---

# 36. Test Interaction Order

The service should execute operations in the intended order.

Expected:

```text
1. getLogFile()
2. validateLogFile()
3. findFile()
4. delete(existingFile) [when found]
5. determine file size
6. uploadSmallFile() OR uploadLargeFile()
```

The unit tests should verify important ordering where it matters.

For example:

```text
find
  ↓
delete
  ↓
upload
```

should not become:

```text
upload
  ↓
delete
```

---

# 37. Recommended Implementation Sequence

Implement the feature in the following order.

## Step 1 — Confirm Existing SharePoint Services

Before writing new code, inspect the existing project for:

- SharePoint client/service.
- Find-file functionality.
- Delete functionality.
- Existing small-file upload.
- Existing large-file upload.
- Authentication/configuration.
- Existing exception classes.
- Existing response conventions.

Reuse existing implementations wherever possible.

---

## Step 2 — Create/Update Upload Service

Create:

```text
SharePointUploadService
```

with:

```java
void uploadLog();
```

Implement the orchestration flow.

---

## Step 3 — Integrate Existing Find Operation

Call the existing SharePoint find functionality before upload.

Expected:

```text
find target file
```

---

## Step 4 — Reuse Existing Delete Service

If the target exists:

```text
delete existing target
```

Do not duplicate the delete implementation.

---

## Step 5 — Integrate Small/Large Upload

Determine the file size and invoke the appropriate existing upload implementation.

Expected:

```text
small -> small upload
large -> large upload
```

---

## Step 6 — Add Controller

Create:

```text
SharePointController
```

with:

```http
POST /api/sharepoint/upload/log
DELETE /api/sharepoint/upload/log
```

The controller should only delegate to services.

---

## Step 7 — Add Configuration

Externalize the large-file threshold and other environment-specific SharePoint values.

---

## Step 8 — Add Tests

At minimum cover:

- Controller POST.
- Controller DELETE.
- Small upload.
- Large upload.
- Existing file.
- No existing file.
- File missing.
- Find failure.
- Delete failure.
- Upload failure.
- Threshold boundary.

---

# 38. Recommended Final Structure

```text
src/main/java/com/aia
│
├── config
│   ├── SharePointUploadProperties.java
│   └── ...
│
├── controller
│   ├── agent
│   ├── SharePointController.java
│   └── ...
│
├── dao
│   └── ...
│
├── event
│   └── ...
│
├── exception
│   ├── SharePointUploadException.java
│   └── ...
│
├── filter
│   └── ...
│
├── framework
│   └── ...
│
├── model
│   └── ...
│
├── response
│   └── ...
│
├── service
│   ├── SharePointUploadService.java
│   ├── SharePointUploadServiceImpl.java
│   ├── SharePointDeleteService.java
│   └── ...
│
├── util
│   └── ...
│
└── CreditControlApiApplication.java
```

Only add `SharePointClient`, `LogFileProvider`, or other abstractions if an equivalent existing implementation is not already available.

---

# 39. Final Class Responsibility

## SharePointController

```text
POST /api/sharepoint/upload/log
        |
        v
uploadService.uploadLog()
```

and:

```text
DELETE /api/sharepoint/upload/log
        |
        v
deleteService.deleteLog()
```

Nothing more.

---

## SharePointUploadService

```text
uploadLog()
    |
    +-- Get log file
    |
    +-- Validate file
    |
    +-- Find existing SharePoint file
    |
    +-- Delete existing file if found
    |
    +-- Determine file size
    |
    +-- Small upload OR Large upload
    |
    +-- Log result
```

---

## SharePointDeleteService

```text
deleteLog()
    |
    +-- Resolve target file
    |
    +-- Find file
    |
    +-- Delete if found
    |
    +-- Complete
```

---

# 40. Final API

The final API surface is intentionally small:

```text
POST   /api/sharepoint/upload/log
DELETE /api/sharepoint/upload/log
```

No parameters are required.

### POST behaviour

```text
POST /api/sharepoint/upload/log
             |
             v
       Locate log file
             |
             v
       Validate log file
             |
             v
     Find existing file
             |
       +-----+-----+
       |           |
     Found       Not Found
       |           |
       v           |
     Delete        |
       |           |
       +-----+-----+
             |
             v
       Determine size
             |
       +-----+-----+
       |           |
     Small        Large
       |           |
       v           v
 Small upload  Large upload
       |           |
       +-----+-----+
             |
             v
         SharePoint
```

### DELETE behaviour

```text
DELETE /api/sharepoint/upload/log
             |
             v
       Find target file
             |
       +-----+-----+
       |           |
     Found       Not Found
       |           |
       v           v
     Delete      Complete
       |
       v
    Complete
```

---

# 41. Design Principles

The implementation must follow these principles:

1. **Keep the controller thin.**
2. **Use `POST` for the upload trigger.**
3. **Use `DELETE` for the delete trigger.**
4. **Do not accept upload parameters.**
5. **Let the service determine the log file.**
6. **Check whether the target exists before upload.**
7. **Reuse the existing delete service.**
8. **Automatically select small or large upload based on file size.**
9. **Keep the large-file/chunking implementation outside the controller.**
10. **Keep SharePoint API details outside the controller.**
11. **Use configuration for thresholds and environment-specific values.**
12. **Use centralized exception handling.**
13. **Consider concurrent execution in AKS.**
14. **Define replacement/idempotency behaviour explicitly.**
15. **Do not duplicate existing SharePoint functionality.**
16. **Follow the existing `com.aia` package structure and coding conventions.**

---

# 42. Definition of Done

The implementation is considered complete when:

- [ ] `SharePointController` exists under `com.aia.controller`.
- [ ] `POST /api/sharepoint/upload/log` is available.
- [ ] `DELETE /api/sharepoint/upload/log` is available.
- [ ] Neither endpoint requires request parameters.
- [ ] Neither endpoint requires a request body.
- [ ] Controller contains no SharePoint implementation logic.
- [ ] Upload service owns the upload workflow.
- [ ] Existing SharePoint file is checked before upload.
- [ ] Existing delete service is reused.
- [ ] Small files use the small-file upload mechanism.
- [ ] Large files use the large-file upload mechanism.
- [ ] Large-file threshold is configurable.
- [ ] Missing/unreadable log files are handled.
- [ ] SharePoint failures are handled through the application's exception mechanism.
- [ ] Sensitive credentials are not logged or exposed.
- [ ] Controller unit tests are implemented.
- [ ] Small-file upload tests are implemented.
- [ ] Large-file upload tests are implemented.
- [ ] Existing-file/delete tests are implemented.
- [ ] Failure scenarios are tested.
- [ ] Threshold boundary is tested.
- [ ] Concurrency behaviour has been considered for AKS deployment.

---

# 43. Recommended End State

The implementation should ultimately be as simple as:

```text
                 POST /api/sharepoint/upload/log
                              |
                              v
                 SharePointController
                              |
                              v
                    SharePointUploadService
                              |
                 +------------+------------+
                 |                         |
                 v                         v
          Find Existing File          Determine Size
                 |                         |
            +----+----+              +----+----+
            |         |              |         |
          Found     Not Found      Small      Large
            |         |              |         |
            v         |              v         v
        Delete        |        Small Upload Large Upload
            |         |              |         |
            +----+----+--------------+---------+
                       |
                       v
                   SharePoint
```

The key rule is:

> **The controller is only a trigger point. The service owns the workflow. Existing SharePoint/delete functionality should be reused, and the service automatically handles both small and large files without exposing any of those implementation details through the API.**
