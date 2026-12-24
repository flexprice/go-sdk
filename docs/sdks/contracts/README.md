# Contracts

## Overview

### Available Operations

* [QueryContract](#querycontract) - Query contracts
* [UploadContract](#uploadcontract) - Upload contract
* [GetContract](#getcontract) - Get contract
* [ActivateContract](#activatecontract) - Activate contract
* [CompleteContractDraft](#completecontractdraft) - Complete draft contract
* [GetContractDocument](#getcontractdocument) - Get contract document
* [GetContractReview](#getcontractreview) - Get contract review
* [SaveContractReviewStep](#savecontractreviewstep) - Save contract review step

## QueryContract

Use when searching revenue recognition contracts by customer, subscription or contract status. Returns a paginated list.

### Example Usage

<!-- UsageSnippet language="go" operationID="queryContract" method="post" path="/contracts/search" -->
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

    res, err := s.Contracts.QueryContract(ctx, types.ContractFilter{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListContractsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                    | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `ctx`                                                        | [context.Context](https://pkg.go.dev/context#Context)        | :heavy_check_mark:                                           | The context to use for the request.                          |
| `request`                                                    | [types.ContractFilter](../../models/types/contractfilter.md) | :heavy_check_mark:                                           | The request object to use for the request.                   |
| `opts`                                                       | [][dtos.Option](../../models/dtos/option.md)                 | :heavy_minus_sign:                                           | The options for this request.                                |

### Response

**[*dtos.QueryContractResponse](../../models/dtos/querycontractresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## UploadContract

Use when you have a signed contract file to read. Stores the file, creates a draft contract with extraction_status pending and queues AI extraction. Poll GET /contracts/{id} until extraction_status is completed or failed.

### Example Usage

<!-- UsageSnippet language="go" operationID="uploadContract" method="post" path="/contracts/upload" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"os"
	"github.com/flexprice/go-sdk/v2/models/dtos"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    example, fileErr := os.Open("example.file")
    if fileErr != nil {
        panic(fileErr)
    }

    res, err := s.Contracts.UploadContract(ctx, dtos.UploadContractRequest{
        File: dtos.UploadContractFile{
            FileName: "example.file",
            Content: example,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `ctx`                                                                    | [context.Context](https://pkg.go.dev/context#Context)                    | :heavy_check_mark:                                                       | The context to use for the request.                                      |
| `request`                                                                | [dtos.UploadContractRequest](../../models/dtos/uploadcontractrequest.md) | :heavy_check_mark:                                                       | The request object to use for the request.                               |
| `opts`                                                                   | [][dtos.Option](../../models/dtos/option.md)                             | :heavy_minus_sign:                                                       | The options for this request.                                            |

### Response

**[*dtos.UploadContractResponse](../../models/dtos/uploadcontractresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500, 503             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetContract

Use when you need to load a single revenue recognition contract with the subscriptions it covers. Contracts are derived from subscriptions and are read-only.

### Example Usage

<!-- UsageSnippet language="go" operationID="getContract" method="get" path="/contracts/{id}" -->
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

    res, err := s.Contracts.GetContract(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Contract ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetContractResponse](../../models/dtos/getcontractresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ActivateContract

Use when a completed draft contract starts. Activates the contract and its draft subscriptions from term_start, which must not be before the term start it was completed with. With revenue recognition on, its performance obligations follow asynchronously: active, or satisfied once their service has ended.

### Example Usage

<!-- UsageSnippet language="go" operationID="activateContract" method="post" path="/contracts/{id}/activate" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/types"
	"github.com/flexprice/go-sdk/v2/models/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Contracts.ActivateContract(ctx, "<id>", types.ActivateContractRequest{
        TermStart: types.MustTimeFromString("2024-06-18T06:24:00.908Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `id`                                                                           | `string`                                                                       | :heavy_check_mark:                                                             | Contract ID                                                                    |
| `body`                                                                         | [types.ActivateContractRequest](../../models/types/activatecontractrequest.md) | :heavy_check_mark:                                                             | Term start                                                                     |
| `opts`                                                                         | [][dtos.Option](../../models/dtos/option.md)                                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*dtos.ActivateContractResponse](../../models/dtos/activatecontractresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CompleteContractDraft

Use after reviewing a draft contract. Creates its subscription from the charges, and the given performance obligations, as drafts. With activate true, then activates the contract and its subscription; if activation fails the contract stays a completed draft to activate again. With revenue recognition on, its performance obligations follow asynchronously: active, or satisfied once their service has ended.

### Example Usage

<!-- UsageSnippet language="go" operationID="completeContractDraft" method="post" path="/contracts/{id}/complete-draft" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/types"
	"github.com/flexprice/go-sdk/v2/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Contracts.CompleteContractDraft(ctx, "<id>", types.CompleteDraftRequest{
        Charges: []types.CreateContractChargeRequest{
            types.CreateContractChargeRequest{
                BillingTerms: []types.BillingTermInput{
                    types.BillingTermInput{
                        Kind: types.BillingTermKindOnce,
                        ValueType: types.BillingTermValueTypeFixed,
                    },
                },
            },
        },
        Currency: "Baht",
        TermEnd: types.MustTimeFromString("2024-06-25T03:04:12.725Z"),
        TermStart: types.MustTimeFromString("2024-10-25T19:15:07.262Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `ctx`                                                                    | [context.Context](https://pkg.go.dev/context#Context)                    | :heavy_check_mark:                                                       | The context to use for the request.                                      |
| `id`                                                                     | `string`                                                                 | :heavy_check_mark:                                                       | Contract ID                                                              |
| `body`                                                                   | [types.CompleteDraftRequest](../../models/types/completedraftrequest.md) | :heavy_check_mark:                                                       | Customer, products, charges, performance obligations and activation      |
| `opts`                                                                   | [][dtos.Option](../../models/dtos/option.md)                             | :heavy_minus_sign:                                                       | The options for this request.                                            |

### Response

**[*dtos.CompleteContractDraftResponse](../../models/dtos/completecontractdraftresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetContractDocument

Use to open or download the file a contract was uploaded from, exactly as it was uploaded. Contracts that were not uploaded have none.

### Example Usage

<!-- UsageSnippet language="go" operationID="getContractDocument" method="get" path="/contracts/{id}/document" -->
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

    res, err := s.Contracts.GetContractDocument(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.TwoHundredApplicationPdfResponseStream != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Contract ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetContractDocumentResponse](../../models/dtos/getcontractdocumentresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetContractReview

Use to load the reviewer's working copy of an uploaded contract's terms, with derived values and what is left to check. Before the first save it is the extraction.

### Example Usage

<!-- UsageSnippet language="go" operationID="getContractReview" method="get" path="/contracts/{id}/review" -->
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

    res, err := s.Contracts.GetContractReview(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractReviewResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Contract ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetContractReviewResponse](../../models/dtos/getcontractreviewresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## SaveContractReviewStep

Use to save one review step (overview, customer, charges, promises or terms) of an uploaded contract: edited term values, confirmed terms, on the customer step the customer decision, on the charges step added and removed charges, and on the promises step the performance obligations.

### Example Usage

<!-- UsageSnippet language="go" operationID="saveContractReviewStep" method="put" path="/contracts/{id}/review/{step}" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/dtos"
	"github.com/flexprice/go-sdk/v2/models/types"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.Contracts.SaveContractReviewStep(ctx, "<id>", dtos.StepPromises, types.SaveContractReviewRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ContractReviewResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `id`                                                                               | `string`                                                                           | :heavy_check_mark:                                                                 | Contract ID                                                                        |
| `step`                                                                             | [dtos.Step](../../models/dtos/step.md)                                             | :heavy_check_mark:                                                                 | Review step                                                                        |
| `body`                                                                             | [types.SaveContractReviewRequest](../../models/types/savecontractreviewrequest.md) | :heavy_check_mark:                                                                 | Step edits                                                                         |
| `opts`                                                                             | [][dtos.Option](../../models/dtos/option.md)                                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*dtos.SaveContractReviewStepResponse](../../models/dtos/savecontractreviewstepresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |