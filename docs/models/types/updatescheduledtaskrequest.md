# UpdateScheduledTaskRequest


## Fields

| Field                                                                | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `Destinations`                                                       | [][types.ExportDestination](../../models/types/exportdestination.md) | :heavy_minus_sign:                                                   | Nil keeps; empty uses Flexprice storage.                             |
| `EmailConfig`                                                        | [*types.ExportEmailConfig](../../models/types/exportemailconfig.md)  | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Enabled`                                                            | `*bool`                                                              | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Name`                                                               | `*string`                                                            | :heavy_minus_sign:                                                   | N/A                                                                  |
| `Schedule`                                                           | [*types.ExportSchedule](../../models/types/exportschedule.md)        | :heavy_minus_sign:                                                   | N/A                                                                  |