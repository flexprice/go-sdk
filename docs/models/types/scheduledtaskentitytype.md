# ScheduledTaskEntityType

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.ScheduledTaskEntityTypeEvents

// Open enum: custom values can be created with a direct type cast
custom := types.ScheduledTaskEntityType("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `ScheduledTaskEntityTypeEvents`         | events                                  |
| `ScheduledTaskEntityTypeRawEvents`      | raw_events                              |
| `ScheduledTaskEntityTypeInvoice`        | invoice                                 |
| `ScheduledTaskEntityTypeCreditTopups`   | credit_topups                           |
| `ScheduledTaskEntityTypeWalletDebits`   | wallet_debits                           |
| `ScheduledTaskEntityTypeWalletLedger`   | wallet_ledger                           |
| `ScheduledTaskEntityTypeCreditUsage`    | credit_usage                            |
| `ScheduledTaskEntityTypeUsageAnalytics` | usage_analytics                         |
| `ScheduledTaskEntityTypeRevenueFacts`   | revenue_facts                           |
| `ScheduledTaskEntityTypeReport`         | report                                  |
| `ScheduledTaskEntityTypeAnalyticsView`  | analytics_view                          |
| `ScheduledTaskEntityTypeCustomers`      | customers                               |