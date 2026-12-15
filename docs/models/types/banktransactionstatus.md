# BankTransactionStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.BankTransactionStatusPending

// Open enum: custom values can be created with a direct type cast
custom := types.BankTransactionStatus("custom_value")
```


## Values

| Name                             | Value                            |
| -------------------------------- | -------------------------------- |
| `BankTransactionStatusPending`   | pending                          |
| `BankTransactionStatusConfirmed` | confirmed                        |
| `BankTransactionStatusIgnored`   | ignored                          |