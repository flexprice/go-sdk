# MatchClassification

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.MatchClassificationExactMatch

// Open enum: custom values can be created with a direct type cast
custom := types.MatchClassification("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `MatchClassificationExactMatch`         | exact_match                             |
| `MatchClassificationPartialPayment`     | partial_payment                         |
| `MatchClassificationMultipleInvoices`   | multiple_invoices                       |
| `MatchClassificationOverpayment`        | overpayment                             |
| `MatchClassificationLikelyMatch`        | likely_match                            |
| `MatchClassificationAmbiguousMatch`     | ambiguous_match                         |
| `MatchClassificationUnknownCustomer`    | unknown_customer                        |
| `MatchClassificationCustomerUnclear`    | customer_unclear                        |
| `MatchClassificationNoMatchingInvoice`  | no_matching_invoice                     |
| `MatchClassificationDoublePayment`      | double_payment                          |
| `MatchClassificationCurrencyMismatch`   | currency_mismatch                       |
| `MatchClassificationNotCustomerPayment` | not_customer_payment                    |
| `MatchClassificationSuggestionFailed`   | suggestion_failed                       |