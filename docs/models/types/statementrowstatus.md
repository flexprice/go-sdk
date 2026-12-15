# StatementRowStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.StatementRowStatusNew

// Open enum: custom values can be created with a direct type cast
custom := types.StatementRowStatus("custom_value")
```


## Values

| Name                                | Value                               |
| ----------------------------------- | ----------------------------------- |
| `StatementRowStatusNew`             | new                                 |
| `StatementRowStatusAlreadyImported` | already_imported                    |
| `StatementRowStatusDebitIgnored`    | debit_ignored                       |
| `StatementRowStatusUnparseable`     | unparseable                         |