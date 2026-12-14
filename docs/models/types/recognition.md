# Recognition

Recognition is straight_line (over ServiceDuration, or from ServiceStart to ServiceEnd) or point_in_time
(on DeliveryDate).

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.RecognitionStraightLine

// Open enum: custom values can be created with a direct type cast
custom := types.Recognition("custom_value")
```


## Values

| Name                      | Value                     |
| ------------------------- | ------------------------- |
| `RecognitionStraightLine` | straight_line             |
| `RecognitionPointInTime`  | point_in_time             |