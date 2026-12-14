# ContractExtractionStatus

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.ContractExtractionStatusPending

// Open enum: custom values can be created with a direct type cast
custom := types.ContractExtractionStatus("custom_value")
```


## Values

| Name                                 | Value                                |
| ------------------------------------ | ------------------------------------ |
| `ContractExtractionStatusPending`    | pending                              |
| `ContractExtractionStatusProcessing` | processing                           |
| `ContractExtractionStatusCompleted`  | completed                            |
| `ContractExtractionStatusFailed`     | failed                               |