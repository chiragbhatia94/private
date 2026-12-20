# Blob Storage

Amazone S3 or Google’s GCS are blob storages

Blob Storage accounts can be connected with CDNs and serve as origin for edge caches.

Always store url in DB not the actual binary i.e. file in blob, link in db with metadata.

Use presigned urls to allows clients to download or upload the data. Dont pass it through the App Server.

Things to remember:

1. **Durability**: Very high durability
2. **Scalability**: Consider unlimited for interviews
3. **Cost**: low cost
4. **Security**: Highly secure
5. **Upload and Download Directly from the Client using presigned urls**
6. **Chunking for large files**