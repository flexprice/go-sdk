# ReportValueType

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.ReportValueTypeMoney

// Open enum: custom values can be created with a direct type cast
custom := types.ReportValueType("custom_value")
```


## Values

| Name                     | Value                    |
| ------------------------ | ------------------------ |
| `ReportValueTypeMoney`   | money                    |
| `ReportValueTypeCount`   | count                    |
| `ReportValueTypeDays`    | days                     |
| `ReportValueTypePercent` | percent                  |