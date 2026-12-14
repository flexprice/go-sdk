# WaterfallResponse


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `Currencies`                                                          | []`string`                                                            | :heavy_minus_sign:                                                    | every currency with entries, most entries first                       |
| `Currency`                                                            | `*string`                                                             | :heavy_minus_sign:                                                    | the currency reported                                                 |
| `Items`                                                               | [][types.WaterfallRow](../../models/types/waterfallrow.md)            | :heavy_minus_sign:                                                    | N/A                                                                   |
| `Pagination`                                                          | [*types.PaginationResponse](../../models/types/paginationresponse.md) | :heavy_minus_sign:                                                    | N/A                                                                   |
| `Totals`                                                              | [][types.WaterfallCell](../../models/types/waterfallcell.md)          | :heavy_minus_sign:                                                    | per period over all rows, never paged                                 |