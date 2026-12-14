# ExportSchedule


## Fields

| Field                             | Type                              | Required                          | Description                       |
| --------------------------------- | --------------------------------- | --------------------------------- | --------------------------------- |
| `DayOfMonth`                      | `*int64`                          | :heavy_minus_sign:                | Required for monthly.             |
| `DayOfWeek`                       | `*int64`                          | :heavy_minus_sign:                | Required for weekly; 0 is Sunday. |
| `Hour`                            | `*int64`                          | :heavy_minus_sign:                | N/A                               |
| `Minute`                          | `*int64`                          | :heavy_minus_sign:                | N/A                               |
| `Timezone`                        | `string`                          | :heavy_check_mark:                | N/A                               |