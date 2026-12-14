# Customers

## Overview

### Available Operations

* [UpdateCustomer](#updatecustomer) - Update customer
* [CreateCustomer](#createcustomer) - Create customer
* [ListCustomerDeletionRequests](#listcustomerdeletionrequests) - List customer deletion requests
* [GetCustomerByExternalID](#getcustomerbyexternalid) - Get customer by external ID
* [GetCustomerDeletionRequestByExternalID](#getcustomerdeletionrequestbyexternalid) - Get customer deletion request by external ID
* [GetCustomerEntitlementsByExternalID](#getcustomerentitlementsbyexternalid) - Get customer entitlements by external ID
* [GetSubscriptionsForCustomer](#getsubscriptionsforcustomer) - Get subscriptions for customer by external ID
* [CreateCustomerPortalSession](#createcustomerportalsession) - Create customer portal session
* [QueryCustomer](#querycustomer) - Query customers
* [GetCustomerUsageSummary](#getcustomerusagesummary) - Get customer usage summary
* [GetCustomer](#getcustomer) - Get customer
* [DeleteCustomer](#deletecustomer) - Delete customer
* [ChangeCustomerBillingEntity](#changecustomerbillingentity) - Change customer billing entity
* [GetCustomerDeletionRequest](#getcustomerdeletionrequest) - Get customer deletion request
* [CreateCustomerDeletionRequest](#createcustomerdeletionrequest) - Create customer deletion request
* [GetCustomerEntitlements](#getcustomerentitlements) - Get customer entitlements
* [GetCustomerUpcomingGrants](#getcustomerupcominggrants) - Get upcoming credit grant applications
* [ListCustomerPaymentIntegrations](#listcustomerpaymentintegrations) - List customer payment integrations
* [ListCustomerPaymentMethods](#listcustomerpaymentmethods) - List customer payment methods

## UpdateCustomer

Use when updating customer details (e.g. name, email, or metadata). Identify by id or external_customer_id.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateCustomer" method="put" path="/customers" -->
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

    res, err := s.Customers.UpdateCustomer(ctx, types.UpdateCustomerRequest{}, nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `ctx`                                                                      | [context.Context](https://pkg.go.dev/context#Context)                      | :heavy_check_mark:                                                         | The context to use for the request.                                        |
| `body`                                                                     | [types.UpdateCustomerRequest](../../models/types/updatecustomerrequest.md) | :heavy_check_mark:                                                         | Customer                                                                   |
| `id`                                                                       | `*string`                                                                  | :heavy_minus_sign:                                                         | Customer ID                                                                |
| `externalCustomerID`                                                       | `*string`                                                                  | :heavy_minus_sign:                                                         | Customer External ID                                                       |
| `opts`                                                                     | [][dtos.Option](../../models/dtos/option.md)                               | :heavy_minus_sign:                                                         | The options for this request.                                              |

### Response

**[*dtos.UpdateCustomerResponse](../../models/dtos/updatecustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CreateCustomer

Use when onboarding a new billing customer (e.g. sign-up or CRM sync). Ideal for linking via external_customer_id to your app's user id.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCustomer" method="post" path="/customers" -->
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

    res, err := s.Customers.CreateCustomer(ctx, types.CreateCustomerRequest{
        ExternalID: "<id>",
        Name: "<value>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                  | Type                                                                       | Required                                                                   | Description                                                                |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `ctx`                                                                      | [context.Context](https://pkg.go.dev/context#Context)                      | :heavy_check_mark:                                                         | The context to use for the request.                                        |
| `request`                                                                  | [types.CreateCustomerRequest](../../models/types/createcustomerrequest.md) | :heavy_check_mark:                                                         | The request object to use for the request.                                 |
| `opts`                                                                     | [][dtos.Option](../../models/dtos/option.md)                               | :heavy_minus_sign:                                                         | The options for this request.                                              |

### Response

**[*dtos.CreateCustomerResponse](../../models/dtos/createcustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListCustomerDeletionRequests

Use when reviewing deletion requests across customers, including suppressed customers. Requires Super Admin access; service-account credentials are rejected. Lists the current environment only.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCustomerDeletionRequests" method="get" path="/customers/deletion-requests" -->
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

    res, err := s.Customers.ListCustomerDeletionRequests(ctx, dtos.ListCustomerDeletionRequestsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListCustomerDeletionRequestsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `request`                                                                                            | [dtos.ListCustomerDeletionRequestsRequest](../../models/dtos/listcustomerdeletionrequestsrequest.md) | :heavy_check_mark:                                                                                   | The request object to use for the request.                                                           |
| `opts`                                                                                               | [][dtos.Option](../../models/dtos/option.md)                                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*dtos.ListCustomerDeletionRequestsResponse](../../models/dtos/listcustomerdeletionrequestsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerByExternalID

Use when resolving a customer by your app's id (e.g. from your user table). Ideal for integrations that key by external id.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerByExternalId" method="get" path="/customers/external/{external_id}" -->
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

    res, err := s.Customers.GetCustomerByExternalID(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `externalID`                                          | `string`                                              | :heavy_check_mark:                                    | Customer External ID                                  |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetCustomerByExternalIDResponse](../../models/dtos/getcustomerbyexternalidresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerDeletionRequestByExternalID

Use when checking the open deletion request of a customer by your own customer id. Requires Super Admin access; service-account credentials are rejected.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerDeletionRequestByExternalID" method="get" path="/customers/external/{external_id}/deletion-request" -->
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

    res, err := s.Customers.GetCustomerDeletionRequestByExternalID(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerDeletionRequestResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `externalID`                                          | `string`                                              | :heavy_check_mark:                                    | Customer external ID                                  |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetCustomerDeletionRequestByExternalIDResponse](../../models/dtos/getcustomerdeletionrequestbyexternalidresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerEntitlementsByExternalID

Use when checking entitlements by your app's customer id (e.g. feature gating at the edge). Supports optional filters (feature_ids, subscription_ids).

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerEntitlementsByExternalID" method="get" path="/customers/external/{external_id}/entitlements" -->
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

    res, err := s.Customers.GetCustomerEntitlementsByExternalID(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerEntitlementsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                         | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `ctx`                                                             | [context.Context](https://pkg.go.dev/context#Context)             | :heavy_check_mark:                                                | The context to use for the request.                               |
| `externalID`                                                      | `string`                                                          | :heavy_check_mark:                                                | Customer External ID                                              |
| `refreshGrants`                                                   | `*bool`                                                           | :heavy_minus_sign:                                                | Evaluate entitlement grants before returning their usage (slower) |
| `opts`                                                            | [][dtos.Option](../../models/dtos/option.md)                      | :heavy_minus_sign:                                                | The options for this request.                                     |

### Response

**[*dtos.GetCustomerEntitlementsByExternalIDResponse](../../models/dtos/getcustomerentitlementsbyexternalidresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetSubscriptionsForCustomer

Returns all subscriptions for a customer looked up by external_id, with line-item meters and entitlements attached (no pagination).

### Example Usage

<!-- UsageSnippet language="go" operationID="getSubscriptionsForCustomer" method="get" path="/customers/external/{external_id}/subscriptions" -->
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

    res, err := s.Customers.GetSubscriptionsForCustomer(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.ListSubscriptionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                               | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                                   | [context.Context](https://pkg.go.dev/context#Context)                                                                   | :heavy_check_mark:                                                                                                      | The context to use for the request.                                                                                     |
| `externalID`                                                                                                            | `string`                                                                                                                | :heavy_check_mark:                                                                                                      | Customer External ID                                                                                                    |
| `expand`                                                                                                                | `*string`                                                                                                               | :heavy_minus_sign:                                                                                                      | Comma-separated fields to expand: subscription_line_items, subscription_line_items.meters, entitlements, plan, customer |
| `opts`                                                                                                                  | [][dtos.Option](../../models/dtos/option.md)                                                                            | :heavy_minus_sign:                                                                                                      | The options for this request.                                                                                           |

### Response

**[*dtos.GetSubscriptionsForCustomerResponse](../../models/dtos/getsubscriptionsforcustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CreateCustomerPortalSession

Use when sending a customer to their self-serve billing portal (invoices, usage, payment methods). Returns a short-lived URL and token scoped to that customer.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCustomerPortalSession" method="get" path="/customers/portal/{external_id}" -->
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

    res, err := s.Customers.CreateCustomerPortalSession(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.PortalSessionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `externalID`                                          | `string`                                              | :heavy_check_mark:                                    | Customer external ID                                  |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.CreateCustomerPortalSessionResponse](../../models/dtos/createcustomerportalsessionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## QueryCustomer

Use when listing or searching customers (e.g. admin CRM or reporting). Returns a paginated list; supports filtering and sorting.

### Example Usage

<!-- UsageSnippet language="go" operationID="queryCustomer" method="post" path="/customers/search" -->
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

    res, err := s.Customers.QueryCustomer(ctx, types.CustomerFilter{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListCustomersResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                    | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `ctx`                                                        | [context.Context](https://pkg.go.dev/context#Context)        | :heavy_check_mark:                                           | The context to use for the request.                          |
| `request`                                                    | [types.CustomerFilter](../../models/types/customerfilter.md) | :heavy_check_mark:                                           | The request object to use for the request.                   |
| `opts`                                                       | [][dtos.Option](../../models/dtos/option.md)                 | :heavy_minus_sign:                                           | The options for this request.                                |

### Response

**[*dtos.QueryCustomerResponse](../../models/dtos/querycustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerUsageSummary

Use when showing a customer's usage (e.g. portal or overage alerts). Identify by customer_id or customer_lookup_key; supports filters.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerUsageSummary" method="get" path="/customers/usage" -->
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

    res, err := s.Customers.GetCustomerUsageSummary(ctx, dtos.GetCustomerUsageSummaryRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerUsageSummaryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `request`                                                                                  | [dtos.GetCustomerUsageSummaryRequest](../../models/dtos/getcustomerusagesummaryrequest.md) | :heavy_check_mark:                                                                         | The request object to use for the request.                                                 |
| `opts`                                                                                     | [][dtos.Option](../../models/dtos/option.md)                                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*dtos.GetCustomerUsageSummaryResponse](../../models/dtos/getcustomerusagesummaryresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomer

Use when you need to load a single customer (e.g. for a billing portal or to attach a subscription).

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomer" method="get" path="/customers/{id}" -->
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

    res, err := s.Customers.GetCustomer(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetCustomerResponse](../../models/dtos/getcustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## DeleteCustomer

Use when removing a customer (e.g. GDPR or churn). Returns 204 No Content on success.

### Example Usage

<!-- UsageSnippet language="go" operationID="deleteCustomer" method="delete" path="/customers/{id}" -->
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

    res, err := s.Customers.DeleteCustomer(ctx, "<id>")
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
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.DeleteCustomerResponse](../../models/dtos/deletecustomerresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ChangeCustomerBillingEntity

Use when a customer was created under the wrong billing entity. Moves the customer, its grouped-invoicing children and their draft invoices to the given entity; finalized, voided and skipped invoices keep their entity. A customer billed through a parent is rejected; move the parent instead. Requires billing entities to be enabled.

### Example Usage

<!-- UsageSnippet language="go" operationID="changeCustomerBillingEntity" method="post" path="/customers/{id}/billing-entity" -->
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

    res, err := s.Customers.ChangeCustomerBillingEntity(ctx, "<id>", types.ChangeCustomerBillingEntityRequest{
        BillingEntityID: "<id>",
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ChangeCustomerBillingEntityResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                            | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                                | :heavy_check_mark:                                                                                   | The context to use for the request.                                                                  |
| `id`                                                                                                 | `string`                                                                                             | :heavy_check_mark:                                                                                   | Customer ID                                                                                          |
| `body`                                                                                               | [types.ChangeCustomerBillingEntityRequest](../../models/types/changecustomerbillingentityrequest.md) | :heavy_check_mark:                                                                                   | Target billing entity                                                                                |
| `opts`                                                                                               | [][dtos.Option](../../models/dtos/option.md)                                                         | :heavy_minus_sign:                                                                                   | The options for this request.                                                                        |

### Response

**[*dtos.ChangeCustomerBillingEntityResponse](../../models/dtos/changecustomerbillingentityresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerDeletionRequest

Use when checking the open deletion request of a customer. Requires Super Admin access; service-account credentials are rejected.

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerDeletionRequest" method="get" path="/customers/{id}/deletion-request" -->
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

    res, err := s.Customers.GetCustomerDeletionRequest(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerDeletionRequestResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetCustomerDeletionRequestResponse](../../models/dtos/getcustomerdeletionrequestresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CreateCustomerDeletionRequest

Use when a customer asks to be deleted. Requires Super Admin access; service-account credentials are rejected. Records the request and suppresses the customer, which becomes unreadable; repeat calls return the existing open request.

### Example Usage

<!-- UsageSnippet language="go" operationID="createCustomerDeletionRequest" method="post" path="/customers/{id}/deletion-request" -->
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

    res, err := s.Customers.CreateCustomerDeletionRequest(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerDeletionRequestResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `ctx`                                                                                       | [context.Context](https://pkg.go.dev/context#Context)                                       | :heavy_check_mark:                                                                          | The context to use for the request.                                                         |
| `id`                                                                                        | `string`                                                                                    | :heavy_check_mark:                                                                          | Customer ID                                                                                 |
| `body`                                                                                      | [*types.CreateCustomerDeletionRequest](../../models/types/createcustomerdeletionrequest.md) | :heavy_minus_sign:                                                                          | Deletion request                                                                            |
| `opts`                                                                                      | [][dtos.Option](../../models/dtos/option.md)                                                | :heavy_minus_sign:                                                                          | The options for this request.                                                               |

### Response

**[*dtos.CreateCustomerDeletionRequestResponse](../../models/dtos/createcustomerdeletionrequestresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerEntitlements

Use when checking what a customer can access (e.g. feature gating or usage limits). Supports optional filters (feature_ids, subscription_ids).

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerEntitlements" method="get" path="/customers/{id}/entitlements" -->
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

    res, err := s.Customers.GetCustomerEntitlements(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.CustomerEntitlementsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                         | Type                                                              | Required                                                          | Description                                                       |
| ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------- |
| `ctx`                                                             | [context.Context](https://pkg.go.dev/context#Context)             | :heavy_check_mark:                                                | The context to use for the request.                               |
| `id`                                                              | `string`                                                          | :heavy_check_mark:                                                | Customer ID                                                       |
| `refreshGrants`                                                   | `*bool`                                                           | :heavy_minus_sign:                                                | Evaluate entitlement grants before returning their usage (slower) |
| `opts`                                                            | [][dtos.Option](../../models/dtos/option.md)                      | :heavy_minus_sign:                                                | The options for this request.                                     |

### Response

**[*dtos.GetCustomerEntitlementsResponse](../../models/dtos/getcustomerentitlementsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetCustomerUpcomingGrants

Use when showing upcoming or pending credits for a customer (e.g. in a portal or for forecasting).

### Example Usage

<!-- UsageSnippet language="go" operationID="getCustomerUpcomingGrants" method="get" path="/customers/{id}/grants/upcoming" -->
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

    res, err := s.Customers.GetCustomerUpcomingGrants(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.ListCreditGrantApplicationsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetCustomerUpcomingGrantsResponse](../../models/dtos/getcustomerupcominggrantsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListCustomerPaymentIntegrations

Use to learn which connected gateways can serve this customer and what each can do: check out, auto-charge, list methods, add a method (with the method types it sets up, e.g. enach for Razorpay), set a default.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCustomerPaymentIntegrations" method="get" path="/customers/{id}/payment-integrations" -->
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

    res, err := s.Customers.ListCustomerPaymentIntegrations(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.IntegrationsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.ListCustomerPaymentIntegrationsResponse](../../models/dtos/listcustomerpaymentintegrationsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListCustomerPaymentMethods

Use when you need a customer's saved payment methods across every connected gateway, including whether each can be auto-charged. Only gateways that can list saved methods are included.

### Example Usage

<!-- UsageSnippet language="go" operationID="listCustomerPaymentMethods" method="get" path="/customers/{id}/payment-methods" -->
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

    res, err := s.Customers.ListCustomerPaymentMethods(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.SavedPaymentMethodsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Customer ID                                           |
| `providers`                                           | []`string`                                            | :heavy_minus_sign:                                    | Limit to these payment gateways                       |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.ListCustomerPaymentMethodsResponse](../../models/dtos/listcustomerpaymentmethodsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |