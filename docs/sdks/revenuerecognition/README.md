# RevenueRecognition

## Overview

### Available Operations

* [RecognizeRevenue](#recognizerevenue) - Recognize revenue
* [GetRevenueRecognition](#getrevenuerecognition) - Get revenue recognition run

## RecognizeRevenue

Use to recognize revenue now instead of waiting for the daily run, for one contract, one customer or the whole environment. Posts billing the hooks missed, then recomputes the non-finalized (preview and draft) recognition entries; finalized entries are never changed. Runs in the background; poll GET /revenue_recognition/recognize/{workflow_id}.

### Example Usage

<!-- UsageSnippet language="go" operationID="recognizeRevenue" method="post" path="/revenue_recognition/recognize" -->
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

    res, err := s.RevenueRecognition.RecognizeRevenue(ctx, types.RecognizeRevenueRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.RevenueRecognitionRunResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `request`                                                                      | [types.RecognizeRevenueRequest](../../models/types/recognizerevenuerequest.md) | :heavy_check_mark:                                                             | The request object to use for the request.                                     |
| `opts`                                                                         | [][dtos.Option](../../models/dtos/option.md)                                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*dtos.RecognizeRevenueResponse](../../models/dtos/recognizerevenueresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404, 409        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetRevenueRecognition

Use to follow a run started from POST /revenue_recognition/recognize: queued, running, completed or failed.

### Example Usage

<!-- UsageSnippet language="go" operationID="getRevenueRecognition" method="get" path="/revenue_recognition/recognize/{workflow_id}" -->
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

    res, err := s.RevenueRecognition.GetRevenueRecognition(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.RevenueRecognitionRunResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                   | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `ctx`                                                                       | [context.Context](https://pkg.go.dev/context#Context)                       | :heavy_check_mark:                                                          | The context to use for the request.                                         |
| `workflowID`                                                                | `string`                                                                    | :heavy_check_mark:                                                          | Workflow ID returned when the run started                                   |
| `runID`                                                                     | `*string`                                                                   | :heavy_minus_sign:                                                          | Run ID returned when the run started; omit for the workflow ID's latest run |
| `opts`                                                                      | [][dtos.Option](../../models/dtos/option.md)                                | :heavy_minus_sign:                                                          | The options for this request.                                               |

### Response

**[*dtos.GetRevenueRecognitionResponse](../../models/dtos/getrevenuerecognitionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |