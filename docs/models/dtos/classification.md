# Classification

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/dtos"
)

value := dtos.ClassificationExactMatch
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `ClassificationExactMatch`         | exact_match                        |
| `ClassificationPartialPayment`     | partial_payment                    |
| `ClassificationMultipleInvoices`   | multiple_invoices                  |
| `ClassificationOverpayment`        | overpayment                        |
| `ClassificationLikelyMatch`        | likely_match                       |
| `ClassificationAmbiguousMatch`     | ambiguous_match                    |
| `ClassificationUnknownCustomer`    | unknown_customer                   |
| `ClassificationCustomerUnclear`    | customer_unclear                   |
| `ClassificationNoMatchingInvoice`  | no_matching_invoice                |
| `ClassificationDoublePayment`      | double_payment                     |
| `ClassificationCurrencyMismatch`   | currency_mismatch                  |
| `ClassificationNotCustomerPayment` | not_customer_payment               |
| `ClassificationSuggestionFailed`   | suggestion_failed                  |