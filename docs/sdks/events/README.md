# Events

## Overview

### Available Operations

* [IngestEvent](#ingestevent) - Ingest event
* [GetUsageAnalytics](#getusageanalytics) - Get usage analytics
* [IngestEventsBulk](#ingesteventsbulk) - Bulk ingest events
* [ListEventDeletions](#listeventdeletions) - List event deletions
* [DeleteEvents](#deleteevents) - Delete events
* [GetEventDeletion](#geteventdeletion) - Get event deletion status
* [RetryEventDeletion](#retryeventdeletion) - Retry event deletion
* [GetEvent](#getevent) - Get event
* [ListRawEvents](#listrawevents) - List raw events
* [GetUsageStatistics](#getusagestatistics) - Get usage statistics
* [GetUsageByMeter](#getusagebymeter) - Get usage by meter

## IngestEvent

Use when sending a single usage event from your app (e.g. one API call or one GB stored). Events are processed asynchronously; returns 202 with event_id.

### Example Usage

<!-- UsageSnippet language="go" operationID="ingestEvent" method="post" path="/events" -->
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

    res, err := s.Events.IngestEvent(ctx, types.IngestEventRequest{
        CustomerID: flexprice.Pointer("customer456"),
        EventID: flexprice.Pointer("event123"),
        EventName: "api_request",
        ExternalCustomerID: "customer456",
        Properties: map[string]string{
            ""response_status"": "200}",
            "{"request_size"": "100",
        },
        Source: flexprice.Pointer("api"),
        Timestamp: flexprice.Pointer("2024-03-20T15:04:05Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                            | Type                                                                 | Required                                                             | Description                                                          |
| -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `ctx`                                                                | [context.Context](https://pkg.go.dev/context#Context)                | :heavy_check_mark:                                                   | The context to use for the request.                                  |
| `request`                                                            | [types.IngestEventRequest](../../models/types/ingesteventrequest.md) | :heavy_check_mark:                                                   | The request object to use for the request.                           |
| `opts`                                                               | [][dtos.Option](../../models/dtos/option.md)                         | :heavy_minus_sign:                                                   | The options for this request.                                        |

### Response

**[*dtos.IngestEventResponse](../../models/dtos/ingesteventresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500, 503             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetUsageAnalytics

Use when building analytics views (e.g. usage by feature or customer over time). Supports filtering, grouping, and time-series breakdown.
Groups and regular-meter time-series points contain usage-proportional cost allocations, not independently priced charges.
Source/property filters return the unfiltered usage charge for the same time range multiplied by filtered quantity / full quantity; groups split that filtered share. Filtered costs exclude commitments and true-up.
When full quantity is zero, no proportional rate is defined; costs retain direct per-group/per-bucket pricing.
Analytics are eventually consistent: concurrent ingestion or late events can make filtered allocations approximate across separate reads. These allocations are not an invoice preview.
For non-additive meters such as MAX, quantities use the meter's aggregation, so individual group shares can change when filtering or grouping changes.

### Example Usage

<!-- UsageSnippet language="go" operationID="getUsageAnalytics" method="post" path="/events/analytics" -->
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

    res, err := s.Events.GetUsageAnalytics(ctx, types.GetUsageAnalyticsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.GetUsageAnalyticsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [types.GetUsageAnalyticsRequest](../../models/types/getusageanalyticsrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.GetUsageAnalyticsResponse](../../models/dtos/getusageanalyticsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## IngestEventsBulk

Use when batching usage events (e.g. backfill or high-volume ingestion). More efficient than single event calls; returns 202 when accepted.

### Example Usage

<!-- UsageSnippet language="go" operationID="ingestEventsBulk" method="post" path="/events/bulk" -->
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

    res, err := s.Events.IngestEventsBulk(ctx, types.BulkIngestEventRequest{
        Events: []types.IngestEventRequest{},
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.Object != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [types.BulkIngestEventRequest](../../models/types/bulkingesteventrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][dtos.Option](../../models/dtos/option.md)                                 | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*dtos.IngestEventsBulkResponse](../../models/dtos/ingesteventsbulkresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500, 503             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListEventDeletions

Lists event deletion requests of the current environment, newest first, one item per request. A bulk request across several customers is one item.

### Example Usage

<!-- UsageSnippet language="go" operationID="listEventDeletions" method="get" path="/events/delete" -->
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

    res, err := s.Events.ListEventDeletions(ctx, dtos.ListEventDeletionsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListResponseDtoEventDeletionStatusResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [dtos.ListEventDeletionsRequest](../../models/dtos/listeventdeletionsrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.ListEventDeletionsResponse](../../models/dtos/listeventdeletionsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## DeleteEvents

Hard-deletes ingested events and the meter usage they produced for the named customers and period, optionally narrowed by feature or by exact event id. Irreversible. The deletion is asynchronous: a 202 only means the request was accepted and queued, and a schedule that runs every 30 minutes picks it up; pickup can take longer behind other requests. Poll GET /events/delete/{request_id} for the outcome. Synchronous refusals are an invalid request, a marketplace customer, an already invoiced period, a manually edited draft invoice in the period, a deletion already in progress, and replicated ClickHouse. A request with more than 1,000,000 events (TOO_MANY_EVENTS) or an event shared with a meter outside the request (MULTIPLE_METERS_PER_EVENT) is accepted, then surfaces as FAILED with a failure_reason.

### Example Usage

<!-- UsageSnippet language="go" operationID="deleteEvents" method="post" path="/events/delete" -->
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

    res, err := s.Events.DeleteEvents(ctx, types.DeleteEventsRequest{
        ExternalCustomerIds: []string{
            "<value 1>",
            "<value 2>",
        },
        PeriodEnd: types.MustTimeFromString("2026-03-28T00:00:00Z"),
        PeriodStart: types.MustTimeFromString("2026-03-01T00:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DeleteEventsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                              | Type                                                                   | Required                                                               | Description                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `ctx`                                                                  | [context.Context](https://pkg.go.dev/context#Context)                  | :heavy_check_mark:                                                     | The context to use for the request.                                    |
| `request`                                                              | [types.DeleteEventsRequest](../../models/types/deleteeventsrequest.md) | :heavy_check_mark:                                                     | The request object to use for the request.                             |
| `opts`                                                                 | [][dtos.Option](../../models/dtos/option.md)                           | :heavy_minus_sign:                                                     | The options for this request.                                          |

### Response

**[*dtos.DeleteEventsResponse](../../models/dtos/deleteeventsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 409        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetEventDeletion

Returns the progress of an event deletion request. A new request stays DELETING at step WAITING until a scheduled run picks it up. Runs start every 30 minutes; pickup can take longer behind other requests. A FAILED request carries a failure_reason: TOO_MANY_EVENTS or MULTIPLE_METERS_PER_EVENT. A DELETING request with a last_error is skipped by the schedule until it is retried.

### Example Usage

<!-- UsageSnippet language="go" operationID="getEventDeletion" method="get" path="/events/delete/{request_id}" -->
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

    res, err := s.Events.GetEventDeletion(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.EventDeletionStatusResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `requestID`                                           | `string`                                              | :heavy_check_mark:                                    | Deletion request id                                   |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetEventDeletionResponse](../../models/dtos/geteventdeletionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 403, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## RetryEventDeletion

Requeues a deletion request that is still deleting and recorded a failure (last_error). It clears the failure; a later scheduled run picks it up. A request without a recorded failure is already queued for the next scheduled run; poll GET /events/delete/{request_id} for status. A Phase 1 request that predates retry support is refused with 400; it is closed automatically after an hour, then resubmit the deletion.

### Example Usage

<!-- UsageSnippet language="go" operationID="retryEventDeletion" method="post" path="/events/delete/{request_id}/retry" -->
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

    res, err := s.Events.RetryEventDeletion(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.DeleteEventsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `requestID`                                           | `string`                                              | :heavy_check_mark:                                    | Deletion request id                                   |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.RetryEventDeletionResponse](../../models/dtos/retryeventdeletionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404, 409   | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetEvent

Use when debugging a specific event (e.g. why it failed or how it was aggregated). Reads the meter-usage pipeline; includes processing status and step-by-step debug tracker when unprocessed. Uses ?id= query param because event IDs can contain "/".

### Example Usage

<!-- UsageSnippet language="go" operationID="getEvent" method="get" path="/events/lookup" -->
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

    res, err := s.Events.GetEvent(ctx, "<id>", "<id>", nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.GetEventByIDResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                          | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ctx`                                                                              | [context.Context](https://pkg.go.dev/context#Context)                              | :heavy_check_mark:                                                                 | The context to use for the request.                                                |
| `id`                                                                               | `string`                                                                           | :heavy_check_mark:                                                                 | Event ID                                                                           |
| `externalCustomerID`                                                               | `string`                                                                           | :heavy_check_mark:                                                                 | External customer ID the event was ingested with                                   |
| `startTime`                                                                        | `*string`                                                                          | :heavy_minus_sign:                                                                 | Start of the event timestamp window (RFC3339); defaults to 14 days before end_time |
| `endTime`                                                                          | `*string`                                                                          | :heavy_minus_sign:                                                                 | End of the event timestamp window (RFC3339); defaults to now                       |
| `opts`                                                                             | [][dtos.Option](../../models/dtos/option.md)                                       | :heavy_minus_sign:                                                                 | The options for this request.                                                      |

### Response

**[*dtos.GetEventResponse](../../models/dtos/geteventresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListRawEvents

Use when debugging ingestion or exporting raw event data (e.g. support or audit). Returns a paginated list; supports time range and sorting.

### Example Usage

<!-- UsageSnippet language="go" operationID="listRawEvents" method="post" path="/events/query" -->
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

    res, err := s.Events.ListRawEvents(ctx, types.GetEventsRequest{
        EndTime: types.MustNewTimeFromString("2024-12-09T00:00:00Z"),
        Order: flexprice.Pointer("desc"),
        Sort: flexprice.Pointer("timestamp"),
        StartTime: types.MustNewTimeFromString("2024-11-09T00:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GetEventsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                        | Type                                                             | Required                                                         | Description                                                      |
| ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| `ctx`                                                            | [context.Context](https://pkg.go.dev/context#Context)            | :heavy_check_mark:                                               | The context to use for the request.                              |
| `request`                                                        | [types.GetEventsRequest](../../models/types/geteventsrequest.md) | :heavy_check_mark:                                               | The request object to use for the request.                       |
| `opts`                                                           | [][dtos.Option](../../models/dtos/option.md)                     | :heavy_minus_sign:                                               | The options for this request.                                    |

### Response

**[*dtos.ListRawEventsResponse](../../models/dtos/listraweventsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetUsageStatistics

Use when building usage reports or dashboards across events. Supports filters and grouping; defaults to last 7 days if no range provided.

### Example Usage

<!-- UsageSnippet language="go" operationID="getUsageStatistics" method="post" path="/events/usage" -->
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

    res, err := s.Events.GetUsageStatistics(ctx, types.GetUsageRequest{
        AggregationType: types.AggregationTypeCountUnique,
        BillingAnchor: types.MustNewTimeFromString("2024-03-05T14:30:45.123456789Z"),
        CustomerID: flexprice.Pointer("customer456"),
        EndTime: types.MustNewTimeFromString("2024-03-20T00:00:00Z"),
        EventName: "api_request",
        ExternalCustomerID: flexprice.Pointer("customer456"),
        PropertyName: flexprice.Pointer("request_size"),
        StartTime: types.MustNewTimeFromString("2024-03-13T00:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GetUsageResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                      | Type                                                           | Required                                                       | Description                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| `ctx`                                                          | [context.Context](https://pkg.go.dev/context#Context)          | :heavy_check_mark:                                             | The context to use for the request.                            |
| `request`                                                      | [types.GetUsageRequest](../../models/types/getusagerequest.md) | :heavy_check_mark:                                             | The request object to use for the request.                     |
| `opts`                                                         | [][dtos.Option](../../models/dtos/option.md)                   | :heavy_minus_sign:                                             | The options for this request.                                  |

### Response

**[*dtos.GetUsageStatisticsResponse](../../models/dtos/getusagestatisticsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetUsageByMeter

Use when showing usage for a specific meter (e.g. dashboard or overage check). Supports time range, filters, and grouping by customer or subscription.

### Example Usage

<!-- UsageSnippet language="go" operationID="getUsageByMeter" method="post" path="/events/usage/meter" -->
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

    res, err := s.Events.GetUsageByMeter(ctx, types.GetUsageByMeterRequest{
        BillingAnchor: types.MustNewTimeFromString("2024-03-05T14:30:45Z"),
        CustomerID: flexprice.Pointer("customer456"),
        EndTime: types.MustNewTimeFromString("2024-12-09T00:00:00Z"),
        ExternalCustomerID: flexprice.Pointer("user_5"),
        MeterID: "123",
        StartTime: types.MustNewTimeFromString("2024-11-09T00:00:00Z"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GetUsageResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [types.GetUsageByMeterRequest](../../models/types/getusagebymeterrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][dtos.Option](../../models/dtos/option.md)                                 | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*dtos.GetUsageByMeterResponse](../../models/dtos/getusagebymeterresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |