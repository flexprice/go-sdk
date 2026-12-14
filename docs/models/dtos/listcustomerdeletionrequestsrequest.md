# ListCustomerDeletionRequestsRequest


## Fields

| Field                                                   | Type                                                    | Required                                                | Description                                             |
| ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| `States`                                                | []`string`                                              | :heavy_minus_sign:                                      | Filter by deletion state                                |
| `CustomerIds`                                           | []`string`                                              | :heavy_minus_sign:                                      | Filter by customer IDs                                  |
| `SubjectRef`                                            | `*string`                                               | :heavy_minus_sign:                                      | Filter by subject reference                             |
| `StartTime`                                             | `*string`                                               | :heavy_minus_sign:                                      | Requested at or after (RFC3339)                         |
| `EndTime`                                               | `*string`                                               | :heavy_minus_sign:                                      | Requested at or before (RFC3339)                        |
| `Limit`                                                 | `*int64`                                                | :heavy_minus_sign:                                      | Page size                                               |
| `Offset`                                                | `*int64`                                                | :heavy_minus_sign:                                      | Page offset                                             |
| `Sort`                                                  | `*string`                                               | :heavy_minus_sign:                                      | Sort field: created_at, updated_at, requested_at, state |
| `Order`                                                 | `*string`                                               | :heavy_minus_sign:                                      | Sort order: asc or desc                                 |