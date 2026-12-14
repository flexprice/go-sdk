# JournalEntryStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.JournalEntryStatusPreview

// Open enum: custom values can be created with a direct type cast
custom := types.JournalEntryStatus("custom_value")
```


## Values

| Name                          | Value                         |
| ----------------------------- | ----------------------------- |
| `JournalEntryStatusPreview`   | preview                       |
| `JournalEntryStatusDraft`     | draft                         |
| `JournalEntryStatusFinalized` | finalized                     |