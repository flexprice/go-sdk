# DataType

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.DataTypeString

// Open enum: custom values can be created with a direct type cast
custom := types.DataType("custom_value")
```


## Values

| Name             | Value            |
| ---------------- | ---------------- |
| `DataTypeString` | string           |
| `DataTypeNumber` | number           |
| `DataTypeDate`   | date             |
| `DataTypeArray`  | array            |