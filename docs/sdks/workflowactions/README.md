# WorkflowActions

## Overview

### Available Operations

* [ListWorkflowActions](#listworkflowactions) - List workflow actions
* [QueryWorkflowActions](#queryworkflowactions) - Query workflow actions
* [GetWorkflowAction](#getworkflowaction) - Get workflow action

## ListWorkflowActions

Use when building the workflow editor palette: the actions a workflow can use, with their kind and category.

### Example Usage

<!-- UsageSnippet language="go" operationID="listWorkflowActions" method="get" path="/workflows/actions" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/dtos"
	"log"
)

func main() {
    ctx := context.Background()

    s := flexprice.New(
        flexprice.WithSecurity("<YOUR_API_KEY_HERE>"),
    )

    res, err := s.WorkflowActions.ListWorkflowActions(ctx, dtos.ListWorkflowActionsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListWorkflowActionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `request`                                                                          | [dtos.ListWorkflowActionsRequest](../../models/dtos/listworkflowactionsrequest.md) | :heavy_check_mark:                                                                 | The request object to use for the request.                                         |
| `opts`                                                                             | [][dtos.Option](../../models/dtos/option.md)                                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*dtos.ListWorkflowActionsResponse](../../models/dtos/listworkflowactionsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## QueryWorkflowActions

Use when searching the action palette with filters in the request body, for example by category.

### Example Usage

<!-- UsageSnippet language="go" operationID="queryWorkflowActions" method="post" path="/workflows/actions/search" -->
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

    res, err := s.WorkflowActions.QueryWorkflowActions(ctx, types.WorkflowActionFilter{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListWorkflowActionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                | Type                                                                     | Required                                                                 | Description                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `ctx`                                                                    | [context.Context](https://pkg.go.dev/context#Context)                    | :heavy_check_mark:                                                       | The context to use for the request.                                      |
| `request`                                                                | [types.WorkflowActionFilter](../../models/types/workflowactionfilter.md) | :heavy_check_mark:                                                       | The request object to use for the request.                               |
| `opts`                                                                   | [][dtos.Option](../../models/dtos/option.md)                             | :heavy_minus_sign:                                                       | The options for this request.                                            |

### Response

**[*dtos.QueryWorkflowActionsResponse](../../models/dtos/queryworkflowactionsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetWorkflowAction

Use when rendering a step's form: the action's input and output JSON Schemas. x-entity marks a field filled from an entity list and x-format currency marks a currency field.

### Example Usage

<!-- UsageSnippet language="go" operationID="getWorkflowAction" method="get" path="/workflows/actions/{name}" -->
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

    res, err := s.WorkflowActions.GetWorkflowAction(ctx, "<value>")
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowActionSchemaResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `name`                                                | `string`                                              | :heavy_check_mark:                                    | Action name                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetWorkflowActionResponse](../../models/dtos/getworkflowactionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |