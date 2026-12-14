# RevenueRecognitionRunStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.RevenueRecognitionRunStatusQueued

// Open enum: custom values can be created with a direct type cast
custom := types.RevenueRecognitionRunStatus("custom_value")
```


## Values

| Name                                   | Value                                  |
| -------------------------------------- | -------------------------------------- |
| `RevenueRecognitionRunStatusQueued`    | queued                                 |
| `RevenueRecognitionRunStatusRunning`   | running                                |
| `RevenueRecognitionRunStatusCompleted` | completed                              |
| `RevenueRecognitionRunStatusFailed`    | failed                                 |