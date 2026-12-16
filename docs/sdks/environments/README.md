# Environments

## Overview

### Available Operations

* [GetEnvironmentBranding](#getenvironmentbranding) - Get an environment's logo and icon
* [UploadEnvironmentBrandingAsset](#uploadenvironmentbrandingasset) - Upload an environment logo or icon
* [RemoveEnvironmentBrandingAsset](#removeenvironmentbrandingasset) - Remove an environment logo or icon
* [CloneEnvironment](#cloneenvironment) - Clone an environment

## GetEnvironmentBranding

Get the environment's logo and icon URLs; a URL is omitted when that asset is not uploaded.

### Example Usage

<!-- UsageSnippet language="go" operationID="getEnvironmentBranding" method="get" path="/environments/{id}/branding" -->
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

    res, err := s.Environments.GetEnvironmentBranding(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.BrandingResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Environment ID                                        |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetEnvironmentBrandingResponse](../../models/dtos/getenvironmentbrandingresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 403, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## UploadEnvironmentBrandingAsset

Upload the environment's logo or icon as a PNG or JPEG of at most 512 KB. An icon must be square and at least 128 x 128 px; a logo at least 128 px on each side; at most 4,000,000 pixels. Replaces the current asset.

### Example Usage

<!-- UsageSnippet language="go" operationID="uploadEnvironmentBrandingAsset" method="put" path="/environments/{id}/branding/{asset}" -->
```go
package main

import(
	"context"
	flexprice "github.com/flexprice/go-sdk/v2"
	"github.com/flexprice/go-sdk/v2/models/dtos"
	"os"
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

    res, err := s.Environments.UploadEnvironmentBrandingAsset(ctx, "<id>", dtos.UploadEnvironmentBrandingAssetAssetLogo, dtos.UploadEnvironmentBrandingAssetRequestBody{
        File: dtos.UploadEnvironmentBrandingAssetFile{
            FileName: "example.file",
            Content: example,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.BrandingResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                        | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                            | [context.Context](https://pkg.go.dev/context#Context)                                                            | :heavy_check_mark:                                                                                               | The context to use for the request.                                                                              |
| `id`                                                                                                             | `string`                                                                                                         | :heavy_check_mark:                                                                                               | Environment ID                                                                                                   |
| `asset`                                                                                                          | [dtos.UploadEnvironmentBrandingAssetAsset](../../models/dtos/uploadenvironmentbrandingassetasset.md)             | :heavy_check_mark:                                                                                               | Asset                                                                                                            |
| `body`                                                                                                           | [dtos.UploadEnvironmentBrandingAssetRequestBody](../../models/dtos/uploadenvironmentbrandingassetrequestbody.md) | :heavy_check_mark:                                                                                               | N/A                                                                                                              |
| `opts`                                                                                                           | [][dtos.Option](../../models/dtos/option.md)                                                                     | :heavy_minus_sign:                                                                                               | The options for this request.                                                                                    |

### Response

**[*dtos.UploadEnvironmentBrandingAssetResponse](../../models/dtos/uploadenvironmentbrandingassetresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## RemoveEnvironmentBrandingAsset

Remove the environment's logo or icon. Image URLs handed out earlier keep working.

### Example Usage

<!-- UsageSnippet language="go" operationID="removeEnvironmentBrandingAsset" method="delete" path="/environments/{id}/branding/{asset}" -->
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

    res, err := s.Environments.RemoveEnvironmentBrandingAsset(ctx, "<id>", dtos.RemoveEnvironmentBrandingAssetAssetIcon)
    if err != nil {
        log.Fatal(err)
    }
    if res.BrandingResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `id`                                                                                                 | `string`                                                                                             | :heavy_check_mark:                                                                                   | Environment ID                                                                                       |
| `asset`                                                                                              | [dtos.RemoveEnvironmentBrandingAssetAsset](../../models/dtos/removeenvironmentbrandingassetasset.md) | :heavy_check_mark:                                                                                   | Asset                                                                                                |
| `opts`                                                                                               | [][dtos.Option](../../models/dtos/option.md)                                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*dtos.RemoveEnvironmentBrandingAssetResponse](../../models/dtos/removeenvironmentbrandingassetresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CloneEnvironment

Clone all published features and plans from the source environment into a target environment. If target_environment_id is provided, entities are cloned into that existing environment. Otherwise a new environment is created from name and type first.

### Example Usage

<!-- UsageSnippet language="go" operationID="cloneEnvironment" method="post" path="/environments/{id}/clone" -->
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

    res, err := s.Environments.CloneEnvironment(ctx, "<id>", types.CloneEnvironmentRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ModelsTemporalWorkflowResult != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                      | Type                                                                           | Required                                                                       | Description                                                                    |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `ctx`                                                                          | [context.Context](https://pkg.go.dev/context#Context)                          | :heavy_check_mark:                                                             | The context to use for the request.                                            |
| `id`                                                                           | `string`                                                                       | :heavy_check_mark:                                                             | Source Environment ID                                                          |
| `body`                                                                         | [types.CloneEnvironmentRequest](../../models/types/cloneenvironmentrequest.md) | :heavy_check_mark:                                                             | Clone configuration                                                            |
| `opts`                                                                         | [][dtos.Option](../../models/dtos/option.md)                                   | :heavy_minus_sign:                                                             | The options for this request.                                                  |

### Response

**[*dtos.CloneEnvironmentResponse](../../models/dtos/cloneenvironmentresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |