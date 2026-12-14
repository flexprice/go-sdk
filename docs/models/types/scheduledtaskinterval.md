# ScheduledTaskInterval

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.ScheduledTaskIntervalHourly

// Open enum: custom values can be created with a direct type cast
custom := types.ScheduledTaskInterval("custom_value")
```


## Values

| Name                           | Value                          |
| ------------------------------ | ------------------------------ |
| `ScheduledTaskIntervalHourly`  | hourly                         |
| `ScheduledTaskIntervalDaily`   | daily                          |
| `ScheduledTaskIntervalWeekly`  | weekly                         |
| `ScheduledTaskIntervalMonthly` | monthly                        |
| `ScheduledTaskIntervalManual`  | manual                         |