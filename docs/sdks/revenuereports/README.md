# RevenueReports

## Overview

### Available Operations

* [GetArrWaterfall](#getarrwaterfall) - Get ARR waterfall
* [GetInvoicingSchedule](#getinvoicingschedule) - Get invoicing schedule
* [GetRevenueRollforward](#getrevenuerollforward) - Get revenue rollforward
* [GetRevenueWaterfall](#getrevenuewaterfall) - Get revenue waterfall

## GetArrWaterfall

Use when showing ARR or MRR movement across periods (month, week, or day): opening, new, expansion, contraction, churn, closing, unit counts, and NDR, with optional paged per-customer or per-customer-product items.

### Example Usage

<!-- UsageSnippet language="go" operationID="getArrWaterfall" method="post" path="/revenue_reports/arr_waterfall" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.RevenueReports.GetArrWaterfall(ctx, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.ArrWaterfallResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ctx`                                                                  | [context.Context](https://pkg.go.dev/context#Context)                  | :heavy_check_mark:                                                     | The context to use for the request.                                    |
| `request`                                                              | [types.ArrWaterfallRequest](../../models/types/arrwaterfallrequest.md) | :heavy_check_mark:                                                     | The request object to use for the request.                             |
| `opts`                                                                 | [][dtos.Option](../../models/dtos/option.md)                           | :heavy_minus_sign:                                                     | The options for this request.                                          |

### Response

**[*dtos.GetArrWaterfallResponse](../../models/dtos/getarrwaterfallresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetInvoicingSchedule

Use when showing what contracts or subscriptions invoiced, voided and will still invoice per month, as invoice totals. Invoiced and void come from finalized and voided invoices on their billing date; upcoming comes from draft invoices and the invoice preview of each period not invoiced yet. Covers at most 36 months.

### Example Usage

<!-- UsageSnippet language="go" operationID="getInvoicingSchedule" method="post" path="/revenue_reports/invoicing_schedule" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.RevenueReports.GetInvoicingSchedule(ctx, types.InvoicingScheduleRequest{
        Currency: "Metical",
        PeriodEnd: "<value>",
        PeriodStart: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.InvoicingScheduleResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [types.InvoicingScheduleRequest](../../models/types/invoicingschedulerequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.GetInvoicingScheduleResponse](../../models/dtos/getinvoicingscheduleresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetRevenueRollforward

Use when explaining how deferred revenue, unbilled receivable or another ledger account moved in ended months: opening balance, movements by category (invoiced, earned, adjustments, payments, refunds) and closing balance, optionally per customer, contract or performance obligation.

### Example Usage

<!-- UsageSnippet language="go" operationID="getRevenueRollforward" method="post" path="/revenue_reports/rollforward" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.RevenueReports.GetRevenueRollforward(ctx, types.RollforwardRequest{
        PeriodStart: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.RollforwardResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ctx`                                                                | [context.Context](https://pkg.go.dev/context#Context)                | :heavy_check_mark:                                                   | The context to use for the request.                                  |
| `request`                                                            | [types.RollforwardRequest](../../models/types/rollforwardrequest.md) | :heavy_check_mark:                                                   | The request object to use for the request.                           |
| `opts`                                                               | [][dtos.Option](../../models/dtos/option.md)                         | :heavy_minus_sign:                                                   | The options for this request.                                        |

### Response

**[*dtos.GetRevenueRollforwardResponse](../../models/dtos/getrevenuerollforwardresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetRevenueWaterfall

Use when showing revenue per customer, contract or performance obligation and month: actual (posted), pending (earned, not yet posted) and scheduled (invoiced, not yet earned), with optional month-end deferred and unbilled balances. Covers at most 36 months.

### Example Usage

<!-- UsageSnippet language="go" operationID="getRevenueWaterfall" method="post" path="/revenue_reports/waterfall" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.RevenueReports.GetRevenueWaterfall(ctx, types.WaterfallRequest{
        PeriodEnd: "<value>",
        PeriodStart: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.WaterfallResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                        | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `ctx`                                                            | [context.Context](https://pkg.go.dev/context#Context)            | :heavy_check_mark:                                               | The context to use for the request.                              |
| `request`                                                        | [types.WaterfallRequest](../../models/types/waterfallrequest.md) | :heavy_check_mark:                                               | The request object to use for the request.                       |
| `opts`                                                           | [][dtos.Option](../../models/dtos/option.md)                     | :heavy_minus_sign:                                               | The options for this request.                                    |

### Response

**[*dtos.GetRevenueWaterfallResponse](../../models/dtos/getrevenuewaterfallresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |