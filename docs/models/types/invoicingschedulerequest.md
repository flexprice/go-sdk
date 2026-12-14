# InvoicingScheduleRequest


## Fields

| Field                                        | Type                                         | Required                                     | Description                                  |
| -------------------------------------------- | -------------------------------------------- | -------------------------------------------- | -------------------------------------------- |
| `ContractIds`                                | []`string`                                   | :heavy_minus_sign:                           | N/A                                          |
| `Currency`                                   | `string`                                     | :heavy_check_mark:                           | N/A                                          |
| `PeriodEnd`                                  | `string`                                     | :heavy_check_mark:                           | YYYY-MM, at most 36 months from period_start |
| `PeriodStart`                                | `string`                                     | :heavy_check_mark:                           | YYYY-MM                                      |
| `SubscriptionIds`                            | []`string`                                   | :heavy_minus_sign:                           | N/A                                          |