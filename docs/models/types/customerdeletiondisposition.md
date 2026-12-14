# CustomerDeletionDisposition

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.CustomerDeletionDispositionPending

// Open enum: custom values can be created with a direct type cast
custom := types.CustomerDeletionDisposition("custom_value")
```


## Values

| Name                                  | Value                                 |
| ------------------------------------- | ------------------------------------- |
| `CustomerDeletionDispositionPending`  | pending                               |
| `CustomerDeletionDispositionPurged`   | purged                                |
| `CustomerDeletionDispositionRedacted` | redacted                              |
| `CustomerDeletionDispositionRetained` | retained                              |