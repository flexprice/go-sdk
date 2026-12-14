# TriggerForceRunResponse


## Fields

| Field                                         | Type                                          | Required                                      | Description                                   |
| --------------------------------------------- | --------------------------------------------- | --------------------------------------------- | --------------------------------------------- |
| `EndTime`                                     | [*time.Time](https://pkg.go.dev/time#Time)    | :heavy_minus_sign:                            | N/A                                           |
| `Message`                                     | `*string`                                     | :heavy_minus_sign:                            | N/A                                           |
| `Mode`                                        | `*string`                                     | :heavy_minus_sign:                            | "custom" or "automatic"                       |
| `StartTime`                                   | [*time.Time](https://pkg.go.dev/time#Time)    | :heavy_minus_sign:                            | Omitted when the run computes its own window. |
| `WorkflowID`                                  | `*string`                                     | :heavy_minus_sign:                            | N/A                                           |