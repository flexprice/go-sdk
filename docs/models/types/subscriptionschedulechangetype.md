# SubscriptionScheduleChangeType

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.SubscriptionScheduleChangeTypeMarkupChange

// Open enum: custom values can be created with a direct type cast
custom := types.SubscriptionScheduleChangeType("custom_value")
```


## Values

| Name                                         | Value                                        |
| -------------------------------------------- | -------------------------------------------- |
| `SubscriptionScheduleChangeTypeMarkupChange` | markup_change                                |
| `SubscriptionScheduleChangeTypePlanChange`   | plan_change                                  |
| `SubscriptionScheduleChangeTypeCancellation` | cancellation                                 |