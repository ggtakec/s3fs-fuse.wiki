# Google Cloud Storage

Google offers a mostly S3-compatible API to its Cloud Storage offering.  However you must explicitly [configure interoperable storage access](https://cloud.google.com/storage/docs/migrating#migration-simple) to enable this for a given project.  Further you should run s3fs as follows:

```bash
s3fs ${YOUR_BUCKET_NAME} ${YOUR_MOUNT_POINT} \
    -o nomultipart \
    -o passwd_file=${YOUR_PASSWORD_FILE} \
    -o sigv2 \
    -o url=https://storage.googleapis.com
```