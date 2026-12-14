# CreateAPIKeyRequest


## Fields

| Field                                                | Type                                                 | Required                                             | Description                                          |
| ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `AllowedCidrs`                                       | []`string`                                           | :heavy_minus_sign:                                   | N/A                                                  |
| `ExpiresAt`                                          | [*time.Time](https://pkg.go.dev/time#Time)           | :heavy_minus_sign:                                   | N/A                                                  |
| `Name`                                               | `string`                                             | :heavy_check_mark:                                   | N/A                                                  |
| `ServiceAccountID`                                   | `*string`                                            | :heavy_minus_sign:                                   | N/A                                                  |
| `Type`                                               | [types.SecretType](../../models/types/secrettype.md) | :heavy_check_mark:                                   | N/A                                                  |