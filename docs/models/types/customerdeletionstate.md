# CustomerDeletionState

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.CustomerDeletionStatePendingSuppression

// Open enum: custom values can be created with a direct type cast
custom := types.CustomerDeletionState("custom_value")
```


## Values

| Name                                      | Value                                     |
| ----------------------------------------- | ----------------------------------------- |
| `CustomerDeletionStatePendingSuppression` | pending_suppression                       |
| `CustomerDeletionStateSuppressed`         | suppressed                                |
| `CustomerDeletionStateRedacting`          | redacting                                 |
| `CustomerDeletionStateCompleted`          | completed                                 |
| `CustomerDeletionStateFailed`             | failed                                    |
| `CustomerDeletionStateCancelled`          | cancelled                                 |