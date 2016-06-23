
*     S3 Functionality
*     Description: Checks if a specific file exists in a bucket and copies a file from one bucket location to another.
*     Dependacies: aws-sdk
*     Routes: 
      * /s3/file_exists
      * /s3/copy_file

## Examples:

**Check if file exists in given bucket:**

Request

The `file_name` should include the path to the file if it is not in the root of the s3 bucket.
```
curl -X POST -F 'source_bucket=BUCKET_NAME' -F 'file_name=FILE_WITH_PATH'  http://SERVICE_URL/file_exists
```

Response

If `FILE_WITH_PATH` is in the given bucket:
```
{"message":"FILE_WITH_PATH exists."}
```

or

If `FILE_WITH_PATH` is not in the given bucket:
```
{"message":"FILE_WITH_PATH not found."}
```

**Copy file from one bucket location to another:**

Request

The `file_name` should include the path to the file if it is not in the root of the s3 bucket.

The `destination` should include the destination bucket and the full path to the file.
```
curl -X POST -F 'source_bucket=BUCKET_NAME' -F 'file_name=FILE_WITH_PATH' -F 'destination=DESTINATION_WITH_BUCKET_AND_PATH' http://SERVICE_URL/copy_file
```

Response
If file copies:
```
{"message":"FILE_WITH_PATH copied."}
```

or

If file already exists in the destination:
```
{"message":"FILE_WITH_PATH exists."}
```

or

If file not found in source bucket:
```
{"message":"FILE_WITH_PATH not found."}
```