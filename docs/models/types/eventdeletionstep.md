# EventDeletionStep

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.EventDeletionStepWaiting

// Open enum: custom values can be created with a direct type cast
custom := types.EventDeletionStep("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `EventDeletionStepWaiting`            | WAITING                               |
| `EventDeletionStepRecording`          | RECORDING                             |
| `EventDeletionStepDeletingMeterUsage` | DELETING_METER_USAGE                  |
| `EventDeletionStepDeletingEvents`     | DELETING_EVENTS                       |
| `EventDeletionStepVerifying`          | VERIFYING                             |
| `EventDeletionStepRecomputing`        | RECOMPUTING                           |
| `EventDeletionStepCompleting`         | COMPLETING                            |
| `EventDeletionStepRechecking`         | RECHECKING                            |
| `EventDeletionStepDone`               | DONE                                  |