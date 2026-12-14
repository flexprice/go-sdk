# Secrets

## Overview

### Available Operations

* [ListAPIKeys](#listapikeys) - List API keys
* [CreateAPIKey](#createapikey) - Create a new API key
* [DeleteAPIKey](#deleteapikey) - Delete an API key
* [UpdateAPIKey](#updateapikey) - Update an API key's allowed IPs

## ListAPIKeys

Use when listing API keys (e.g. admin view or rotating keys). Returns a paginated list.

### Example Usage

<!-- UsageSnippet language="go" operationID="listApiKeys" method="get" path="/secrets/api/keys" -->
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

    res, err := s.Secrets.ListAPIKeys(ctx, nil, nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.ListSecretsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `limit`                                               | `*int64`                                              | :heavy_minus_sign:                                    | Limit                                                 |
| `offset`                                              | `*int64`                                              | :heavy_minus_sign:                                    | Offset                                                |
| `status`                                              | `*string`                                             | :heavy_minus_sign:                                    | Status (published/archived)                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.ListAPIKeysResponse](../../models/dtos/listapikeysresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CreateAPIKey

Use when issuing a new API key (e.g. for a service account or for the current user). Provide service_account_id to create for a service account.

### Example Usage

<!-- UsageSnippet language="go" operationID="createApiKey" method="post" path="/secrets/api/keys" -->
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

    res, err := s.Secrets.CreateAPIKey(ctx, types.CreateAPIKeyRequest{
        Name: "<value>",
        Type: types.SecretTypePublishableKey,
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CreateAPIKeyResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ctx`                                                                  | [context.Context](https://pkg.go.dev/context#Context)                  | :heavy_check_mark:                                                     | The context to use for the request.                                    |
| `request`                                                              | [types.CreateAPIKeyRequest](../../models/types/createapikeyrequest.md) | :heavy_check_mark:                                                     | The request object to use for the request.                             |
| `opts`                                                                 | [][dtos.Option](../../models/dtos/option.md)                           | :heavy_minus_sign:                                                     | The options for this request.                                          |

### Response

**[*dtos.CreateAPIKeyResponse](../../models/dtos/createapikeyresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## DeleteAPIKey

Use when revoking an API key (e.g. rotation or compromise). Permanently invalidates the key.

### Example Usage

<!-- UsageSnippet language="go" operationID="deleteApiKey" method="delete" path="/secrets/api/keys/{id}" -->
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

    res, err := s.Secrets.DeleteAPIKey(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | API key ID                                            |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.DeleteAPIKeyResponse](../../models/dtos/deleteapikeyresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## UpdateAPIKey

Use when changing which source IPs may use a private API key. Replaces the whole list; an empty list allows all IPs. Changes take up to 2 minutes to apply.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateApiKey" method="patch" path="/secrets/api/keys/{id}" -->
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

    res, err := s.Secrets.UpdateAPIKey(ctx, "<id>", types.UpdateAPIKeyRequest{
        AllowedCidrs: []string{},
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.SecretResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ctx`                                                                  | [context.Context](https://pkg.go.dev/context#Context)                  | :heavy_check_mark:                                                     | The context to use for the request.                                    |
| `id`                                                                   | `string`                                                               | :heavy_check_mark:                                                     | API key ID                                                             |
| `body`                                                                 | [types.UpdateAPIKeyRequest](../../models/types/updateapikeyrequest.md) | :heavy_check_mark:                                                     | API key update request                                                 |
| `opts`                                                                 | [][dtos.Option](../../models/dtos/option.md)                           | :heavy_minus_sign:                                                     | The options for this request.                                          |

### Response

**[*dtos.UpdateAPIKeyResponse](../../models/dtos/updateapikeyresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |