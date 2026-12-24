# WorkflowRuns

## Overview

### Available Operations

* [CreateWorkflowRun](#createworkflowrun) - Trigger workflow run
* [QueryWorkflowRuns](#queryworkflowruns) - Query workflow runs
* [GetWorkflowRun](#getworkflowrun) - Get workflow run

## CreateWorkflowRun

Use when starting a workflow, by workflow_definition_lookup_key or workflow_definition_id, with its input. The run executes the workflow's current version in the background: 202 returns it queued, and GET /workflows/runs/{id} or the workflow_run.completed and workflow_run.failed webhooks give the outcome. Sending the same idempotency_key again returns the run it created, with 200.

### Example Usage

<!-- UsageSnippet language="go" operationID="createWorkflowRun" method="post" path="/workflows/runs" -->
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

    res, err := s.WorkflowRuns.CreateWorkflowRun(ctx, types.CreateWorkflowRunRequest{
        IdempotencyKey: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowRunResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [types.CreateWorkflowRunRequest](../../models/types/createworkflowrunrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.CreateWorkflowRunResponse](../../models/dtos/createworkflowrunresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## QueryWorkflowRuns

Use when listing or searching runs, newest first, filtered by workflow, status or creation time.

### Example Usage

<!-- UsageSnippet language="go" operationID="queryWorkflowRuns" method="post" path="/workflows/runs/search" -->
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

    res, err := s.WorkflowRuns.QueryWorkflowRuns(ctx, types.WorkflowRunFilter{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListWorkflowRunsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                          | Type                                                               | Required                                                           | Description                                                        |
| ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `ctx`                                                              | [context.Context](https://pkg.go.dev/context#Context)              | :heavy_check_mark:                                                 | The context to use for the request.                                |
| `request`                                                          | [types.WorkflowRunFilter](../../models/types/workflowrunfilter.md) | :heavy_check_mark:                                                 | The request object to use for the request.                         |
| `opts`                                                             | [][dtos.Option](../../models/dtos/option.md)                       | :heavy_minus_sign:                                                 | The options for this request.                                      |

### Response

**[*dtos.QueryWorkflowRunsResponse](../../models/dtos/queryworkflowrunsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetWorkflowRun

Use when checking a run's outcome: its status, input, the version it executed, each step's result and, when it failed, the error with the failed step and message.

### Example Usage

<!-- UsageSnippet language="go" operationID="getWorkflowRun" method="get" path="/workflows/runs/{id}" -->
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

    res, err := s.WorkflowRuns.GetWorkflowRun(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowRunResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Workflow run ID                                       |
| `expand`                                              | `*string`                                             | :heavy_minus_sign:                                    | Comma-separated fields to expand: workflow_definition |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetWorkflowRunResponse](../../models/dtos/getworkflowrunresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |