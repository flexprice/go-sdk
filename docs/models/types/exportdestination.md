# ExportDestination


## Fields

| Field                                                             | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Bucket`                                                          | `*string`                                                         | :heavy_minus_sign:                                                | Bucket name.                                                      |
| `ConnectionID`                                                    | `*string`                                                         | :heavy_minus_sign:                                                | N/A                                                               |
| `Encryption`                                                      | [*types.S3EncryptionType](../../models/types/s3encryptiontype.md) | :heavy_minus_sign:                                                | N/A                                                               |
| `EndpointURL`                                                     | `*string`                                                         | :heavy_minus_sign:                                                | Public https S3-compatible endpoint.                              |
| `KeyPrefix`                                                       | `*string`                                                         | :heavy_minus_sign:                                                | Optional object key prefix.                                       |
| `Provider`                                                        | [*types.SecretProvider](../../models/types/secretprovider.md)     | :heavy_minus_sign:                                                | N/A                                                               |
| `Region`                                                          | `*string`                                                         | :heavy_minus_sign:                                                | Cloud region, e.g. us-west-2.                                     |
| `UsePathStyle`                                                    | `*bool`                                                           | :heavy_minus_sign:                                                | Path-style addressing, needed for MinIO.                          |