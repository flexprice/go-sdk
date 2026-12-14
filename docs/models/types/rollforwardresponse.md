# RollforwardResponse


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Currencies`                                                          | []`string`                                                            | :heavy_minus_sign:                                                    | every currency with entries, most entries first                       |
| `Currency`                                                            | `*string`                                                             | :heavy_minus_sign:                                                    | the currency reported                                                 |
| `Items`                                                               | [][types.RollforwardRow](../../models/types/rollforwardrow.md)        | :heavy_minus_sign:                                                    | per period, account and group; empty without group_by                 |
| `Pagination`                                                          | [*types.PaginationResponse](../../models/types/paginationresponse.md) | :heavy_minus_sign:                                                    | N/A                                                                   |
| `Totals`                                                              | [][types.RollforwardRow](../../models/types/rollforwardrow.md)        | :heavy_minus_sign:                                                    | per period and account, all groups                                    |