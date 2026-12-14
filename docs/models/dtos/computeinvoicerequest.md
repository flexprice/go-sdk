# ComputeInvoiceRequest


## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `ID`                                                                                    | `string`                                                                                | :heavy_check_mark:                                                                      | Invoice ID                                                                              |
| `Sync`                                                                                  | `*bool`                                                                                 | :heavy_minus_sign:                                                                      | Compute within the request and return the invoice (default: false, runs asynchronously) |