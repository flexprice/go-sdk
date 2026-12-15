# BankAccountSource

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.BankAccountSourceStatement

// Open enum: custom values can be created with a direct type cast
custom := types.BankAccountSource("custom_value")
```


## Values

| Name                         | Value                        |
| ---------------------------- | ---------------------------- |
| `BankAccountSourceStatement` | statement                    |
| `BankAccountSourceColumn`    | column                       |
| `BankAccountSourceFilename`  | filename                     |
| `BankAccountSourceNone`      | none                         |