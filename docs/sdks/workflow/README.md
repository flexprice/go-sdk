# Workflow

## Overview

### Available Operations

* [CreateWorkflowDefinition](#createworkflowdefinition) - Create workflow definition
* [GetWorkflowDefinitionByLookupKey](#getworkflowdefinitionbylookupkey) - Get workflow definition by lookup key
* [QueryWorkflowDefinitions](#queryworkflowdefinitions) - Query workflow definitions
* [GetWorkflowDefinition](#getworkflowdefinition) - Get workflow definition
* [UpdateWorkflowDefinition](#updateworkflowdefinition) - Update workflow definition
* [DeleteWorkflowDefinition](#deleteworkflowdefinition) - Delete workflow definition
* [GetWorkflowDefinitionVersion](#getworkflowdefinitionversion) - Get workflow definition version

## CreateWorkflowDefinition

Use when saving a new workflow: a named sequence of actions, such as finding or creating a customer and changing its plan, that later runs through POST /workflows/runs. The definition is validated step by step and saved as version 1. A 400 lists every invalid field in details.errors.

### Example Usage

<!-- UsageSnippet language="go" operationID="createWorkflowDefinition" method="post" path="/workflows/definitions" -->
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

    res, err := s.Workflow.CreateWorkflowDefinition(ctx, types.CreateWorkflowDefinitionRequest{
        Definition: types.CreateWorkflowDefinitionRequestDefinition{},
        LookupKey: "<value>",
        Name: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowDefinitionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `request`                                                                                      | [types.CreateWorkflowDefinitionRequest](../../models/types/createworkflowdefinitionrequest.md) | :heavy_check_mark:                                                                             | The request object to use for the request.                                                     |
| `opts`                                                                                         | [][dtos.Option](../../models/dtos/option.md)                                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*dtos.CreateWorkflowDefinitionResponse](../../models/dtos/createworkflowdefinitionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 409        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetWorkflowDefinitionByLookupKey

Use when you know a workflow's lookup key (for example migrate-to-pro) and need the workflow and its current definition. Archived workflows are not found.

### Example Usage

<!-- UsageSnippet language="go" operationID="getWorkflowDefinitionByLookupKey" method="get" path="/workflows/definitions/lookup/{lookup_key}" -->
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

    res, err := s.Workflow.GetWorkflowDefinitionByLookupKey(ctx, "<value>")
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowDefinitionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `lookupKey`                                           | `string`                                              | :heavy_check_mark:                                    | Workflow lookup key                                   |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetWorkflowDefinitionByLookupKeyResponse](../../models/dtos/getworkflowdefinitionbylookupkeyresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 403, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## QueryWorkflowDefinitions

Use when listing or searching the environment's workflows, each with its current version number. Definitions are not included; get a workflow by id for its definition.

### Example Usage

<!-- UsageSnippet language="go" operationID="queryWorkflowDefinitions" method="post" path="/workflows/definitions/search" -->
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

    res, err := s.Workflow.QueryWorkflowDefinitions(ctx, types.WorkflowDefinitionFilter{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListWorkflowDefinitionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [types.WorkflowDefinitionFilter](../../models/types/workflowdefinitionfilter.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.QueryWorkflowDefinitionsResponse](../../models/dtos/queryworkflowdefinitionsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetWorkflowDefinition

Use when you need a workflow and its current definition, for example to open it in the builder.

### Example Usage

<!-- UsageSnippet language="go" operationID="getWorkflowDefinition" method="get" path="/workflows/definitions/{id}" -->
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

    res, err := s.Workflow.GetWorkflowDefinition(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowDefinitionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Workflow ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetWorkflowDefinitionResponse](../../models/dtos/getworkflowdefinitionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 403, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## UpdateWorkflowDefinition

Use when changing a workflow. Send the name and the whole definition; they are validated and saved as a new version, which new runs use at once. Runs already started keep their version.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateWorkflowDefinition" method="put" path="/workflows/definitions/{id}" -->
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

    res, err := s.Workflow.UpdateWorkflowDefinition(ctx, "<id>", types.UpdateWorkflowDefinitionRequest{
        Definition: types.UpdateWorkflowDefinitionRequestDefinition{},
        Name: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowDefinitionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                      | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `ctx`                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                          | :heavy_check_mark:                                                                             | The context to use for the request.                                                            |
| `id`                                                                                           | `string`                                                                                       | :heavy_check_mark:                                                                             | Workflow ID                                                                                    |
| `body`                                                                                         | [types.UpdateWorkflowDefinitionRequest](../../models/types/updateworkflowdefinitionrequest.md) | :heavy_check_mark:                                                                             | Workflow                                                                                       |
| `opts`                                                                                         | [][dtos.Option](../../models/dtos/option.md)                                                   | :heavy_minus_sign:                                                                             | The options for this request.                                                                  |

### Response

**[*dtos.UpdateWorkflowDefinitionResponse](../../models/dtos/updateworkflowdefinitionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404, 409   | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## DeleteWorkflowDefinition

Use when retiring a workflow. The workflow is archived: new runs are refused, runs in flight finish, and its lookup key can be used by a new workflow.

### Example Usage

<!-- UsageSnippet language="go" operationID="deleteWorkflowDefinition" method="delete" path="/workflows/definitions/{id}" -->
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

    res, err := s.Workflow.DeleteWorkflowDefinition(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.SuccessResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Workflow ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.DeleteWorkflowDefinitionResponse](../../models/dtos/deleteworkflowdefinitionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 403, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetWorkflowDefinitionVersion

Use when you need the definition of one saved version of a workflow, for example the version a run executed.

### Example Usage

<!-- UsageSnippet language="go" operationID="getWorkflowDefinitionVersion" method="get" path="/workflows/definitions/{id}/version/{version}" -->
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

    res, err := s.Workflow.GetWorkflowDefinitionVersion(ctx, "<id>", 955158)
    if err != nil {
        log.Fatal(err)
    }
    if res.WorkflowDefinitionVersionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Workflow ID                                           |
| `version`                                             | `int64`                                               | :heavy_check_mark:                                    | Version number                                        |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetWorkflowDefinitionVersionResponse](../../models/dtos/getworkflowdefinitionversionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |