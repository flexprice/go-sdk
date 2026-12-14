# ListScheduledTasksRequest


## Fields

| Field                                                     | Type                                                      | Required                                                  | Description                                               |
| --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| `Limit`                                                   | `*int64`                                                  | :heavy_minus_sign:                                        | Limit                                                     |
| `Offset`                                                  | `*int64`                                                  | :heavy_minus_sign:                                        | Offset                                                    |
| `ConnectionID`                                            | `*string`                                                 | :heavy_minus_sign:                                        | Filter by connection ID                                   |
| `EntityType`                                              | `*string`                                                 | :heavy_minus_sign:                                        | Filter by entity type                                     |
| `Interval`                                                | `*string`                                                 | :heavy_minus_sign:                                        | Filter by interval                                        |
| `Enabled`                                                 | `*bool`                                                   | :heavy_minus_sign:                                        | Filter by enabled status                                  |
| `Origin`                                                  | [*dtos.Origin](../../models/dtos/origin.md)               | :heavy_minus_sign:                                        | Only exports created from this origin                     |
| `ExcludeOrigin`                                           | [*dtos.ExcludeOrigin](../../models/dtos/excludeorigin.md) | :heavy_minus_sign:                                        | Hide exports created from this origin                     |