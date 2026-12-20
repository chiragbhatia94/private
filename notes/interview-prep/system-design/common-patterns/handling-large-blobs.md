# Handling Large Blobs

Use presigned urls for upload and download directly from client. Dont pass through the traffic of downloading from your server.

![image.png](../assets/handling-large-blobs.png)

Key challenges:

- State synchronization between your database metadata and blob storage
- Handling upload failures
- Managing the lifecycle of large files.
- Event notifications from storage services help keep your application state consistent.