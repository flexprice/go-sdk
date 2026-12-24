# WorkflowRunStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.WorkflowRunStatusQueued

// Open enum: custom values can be created with a direct type cast
custom := types.WorkflowRunStatus("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `WorkflowRunStatusQueued`    | queued                       |
| `WorkflowRunStatusRunning`   | running                      |
| `WorkflowRunStatusCompleted` | completed                    |
| `WorkflowRunStatusFailed`    | failed                       |