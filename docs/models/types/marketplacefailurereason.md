# MarketplaceFailureReason

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.MarketplaceFailureReasonAuthFailed

// Open enum: custom values can be created with a direct type cast
custom := types.MarketplaceFailureReason("custom_value")
```


## Values

| Name                                            | Value                                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `MarketplaceFailureReasonAuthFailed`            | auth_failed                                     |
| `MarketplaceFailureReasonConnectionUnavailable` | connection_unavailable                          |
| `MarketplaceFailureReasonMissingMapping`        | missing_mapping                                 |
| `MarketplaceFailureReasonInvalidQuantity`       | invalid_quantity                                |
| `MarketplaceFailureReasonProviderError`         | provider_error                                  |
| `MarketplaceFailureReasonFlushFailed`           | flush_failed                                    |