# ScheduledTasks

## Overview

### Available Operations

* [ListScheduledTasks](#listscheduledtasks) - List scheduled tasks
* [CreateScheduledTask](#createscheduledtask) - Create scheduled task
* [GetScheduledTaskCapabilities](#getscheduledtaskcapabilities) - Get scheduled task capabilities
* [GetScheduledTask](#getscheduledtask) - Get scheduled task
* [UpdateScheduledTask](#updatescheduledtask) - Update a scheduled task
* [DeleteScheduledTask](#deletescheduledtask) - Delete a scheduled task
* [TriggerScheduledTaskRun](#triggerscheduledtaskrun) - Trigger force run

## ListScheduledTasks

Use when listing or managing scheduled tasks in an admin UI. Returns all exports, including those without a connection; supports filtering and pagination.
report and analytics_view rows omit source_config when the caller lacks analytics read access.

### Example Usage

<!-- UsageSnippet language="go" operationID="listScheduledTasks" method="get" path="/tasks/scheduled" -->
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

    res, err := s.ScheduledTasks.ListScheduledTasks(ctx, dtos.ListScheduledTasksRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListScheduledTasksResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                        | Type                                                                             | Required                                                                         | Description                                                                      |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `ctx`                                                                            | [context.Context](https://pkg.go.dev/context#Context)                            | :heavy_check_mark:                                                               | The context to use for the request.                                              |
| `request`                                                                        | [dtos.ListScheduledTasksRequest](../../models/dtos/listscheduledtasksrequest.md) | :heavy_check_mark:                                                               | The request object to use for the request.                                       |
| `opts`                                                                           | [][dtos.Option](../../models/dtos/option.md)                                     | :heavy_minus_sign:                                                               | The options for this request.                                                    |

### Response

**[*dtos.ListScheduledTasksResponse](../../models/dtos/listscheduledtasksresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CreateScheduledTask

Use when setting up recurring data exports or other scheduled jobs. Ideal for report generation or syncing data on a schedule.
connection_id is optional. Without it the export is written to a Flexprice-managed bucket (managed_copy=true) and downloaded from the console; job_config may then only set export_metadata_fields and compression. job_config is required when connection_id is set.
interval is hourly, daily, weekly, monthly or manual; 15MIN, 30MIN and custom are retired and rejected; a pre-existing export may still report one. Clients should tolerate new values. schedule ({hour, minute, day_of_week 0 (Sunday) to 6 (Saturday), day_of_month 1-28, timezone}) is required for weekly and monthly, optional for hourly and daily, and not allowed for manual; timezone is an IANA name and is required inside schedule. Weekly schedules require day_of_week and monthly schedules require day_of_month; each is rejected for other intervals. A schedule time that daylight saving skips or repeats in its timezone (for example 02:30 or 01:30 America/Los_Angeles) is rejected for daily, weekly and monthly exports.
Window = the previous full period before the scheduled time, in the schedule's timezone; weekly = the previous full ISO week (Monday 00:00 to the following Monday 00:00) whatever day_of_week is, so a Sunday run covers the week that ended six days earlier; monthly = previous calendar month; manual = previous UTC day unless a window is given.
email_config recipients are allowed only for daily, weekly, monthly and manual exports; hourly rejects them.
entity_type report or analytics_view exports a predefined report or a saved view and requires source_config ({report_key, report_params} for report, {view_id} for analytics_view); source_config cannot be changed later. Clients should tolerate new entity_type values.
origin is console (default) or customers_page; customers_page requires customer_filter. customer_filter inside source_config limits the export to matching customers, needs origin customers_page, and is allowed for customers, wallet_ledger, invoice, credit_topups, credit_usage and usage_analytics exports and for reports with a customer dimension; entity_type customers requires it. Until customer filtered exports are enabled for the deployment, customer_filter and entity_type customers return 400.
An empty customer_filter exports published customers only; add a status filter to include archived ones. Supported customer_filter fields are filters, metadata, email, billing_entity_id and status; unknown fields and customer id lists are rejected, and limit, offset and sort are ignored.
A customers export is a snapshot of the customer list at run time and ignores the run window; it allows interval daily, weekly, monthly or manual.
run_now (manual exports only) starts a run right after creation, optionally over run_window; the response then carries run.workflow_id. If the run cannot start, the request fails and the export is deleted best-effort; if that delete fails, the error names the export id.
source_config is required for report and analytics_view exports and for customers exports; other entity types accept only customer_filter in it, and only when it is allowed for them. run_window needs both start_time and end_time.
Report sources allow interval daily, weekly, monthly or manual; schedule is required unless manual. The window is the period before the scheduled time's date in the schedule's timezone, as whole UTC days (a Dec 1 00:30 Asia/Kolkata monthly run covers November UTC), and a custom run window must be whole UTC days and its end is exclusive (Nov 1 to Nov 10 excludes Nov 10). A timeseries report grain (or the report's default grain) may not be coarser than the interval: week or month on daily and month on weekly are rejected. export_metadata_fields is not allowed. These exports also need analytics read access.

### Example Usage

<!-- UsageSnippet language="go" operationID="createScheduledTask" method="post" path="/tasks/scheduled" -->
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

    res, err := s.ScheduledTasks.CreateScheduledTask(ctx, types.CreateScheduledTaskRequest{
        EntityType: types.ScheduledTaskEntityTypeUsageAnalytics,
        Interval: types.ScheduledTaskIntervalWeekly,
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.ScheduledTaskResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `request`                                                                            | [types.CreateScheduledTaskRequest](../../models/types/createscheduledtaskrequest.md) | :heavy_check_mark:                                                                   | The request object to use for the request.                                           |
| `opts`                                                                               | [][dtos.Option](../../models/dtos/option.md)                                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*dtos.CreateScheduledTaskResponse](../../models/dtos/createscheduledtaskresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetScheduledTaskCapabilities

Use when building the export form to learn whether email delivery is available and the recipient limit.

### Example Usage

<!-- UsageSnippet language="go" operationID="getScheduledTaskCapabilities" method="get" path="/tasks/scheduled/capabilities" -->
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

    res, err := s.ScheduledTasks.GetScheduledTaskCapabilities(ctx)
    if err != nil {
        log.Fatal(err)
    }
    if res.ScheduledTaskCapabilitiesResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetScheduledTaskCapabilitiesResponse](../../models/dtos/getscheduledtaskcapabilitiesresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetScheduledTask

Use when you need to load a single scheduled task (e.g. to show details in a UI or check its configuration).
report and analytics_view exports need analytics read access; without it this returns 403.

### Example Usage

<!-- UsageSnippet language="go" operationID="getScheduledTask" method="get" path="/tasks/scheduled/{id}" -->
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

    res, err := s.ScheduledTasks.GetScheduledTask(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.ScheduledTaskResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Scheduled Task ID                                     |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetScheduledTaskResponse](../../models/dtos/getscheduledtaskresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## UpdateScheduledTask

Use when pausing, resuming, renaming, rescheduling or changing the email recipients of a scheduled task. Send at least one of enabled, name, schedule or email_config. Email recipients are rejected for hourly exports.
Changing schedule.timezone (an export without a schedule runs in UTC) is rejected once the export has a completed run; create a new export instead. A schedule time that daylight saving skips in its timezone is rejected for daily, weekly and monthly exports.

### Example Usage

<!-- UsageSnippet language="go" operationID="updateScheduledTask" method="put" path="/tasks/scheduled/{id}" -->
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

    res, err := s.ScheduledTasks.UpdateScheduledTask(ctx, "<id>", types.UpdateScheduledTaskRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ScheduledTaskResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                            | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `ctx`                                                                                | [context.Context](https://pkg.go.dev/context#Context)                                | :heavy_check_mark:                                                                   | The context to use for the request.                                                  |
| `id`                                                                                 | `string`                                                                             | :heavy_check_mark:                                                                   | Scheduled Task ID                                                                    |
| `body`                                                                               | [types.UpdateScheduledTaskRequest](../../models/types/updatescheduledtaskrequest.md) | :heavy_check_mark:                                                                   | Update request (enabled, name, schedule)                                             |
| `opts`                                                                               | [][dtos.Option](../../models/dtos/option.md)                                         | :heavy_minus_sign:                                                                   | The options for this request.                                                        |

### Response

**[*dtos.UpdateScheduledTaskResponse](../../models/dtos/updatescheduledtaskresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## DeleteScheduledTask

Use when removing a scheduled task from the active roster. Archives the task and removes it from the scheduler (soft delete).

### Example Usage

<!-- UsageSnippet language="go" operationID="deleteScheduledTask" method="delete" path="/tasks/scheduled/{id}" -->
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

    res, err := s.ScheduledTasks.DeleteScheduledTask(ctx, "<id>")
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
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Scheduled Task ID                                     |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.DeleteScheduledTaskResponse](../../models/dtos/deletescheduledtaskresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## TriggerScheduledTaskRun

Use when you need to run a scheduled export immediately (e.g. on-demand report or catch-up). Supports optional custom time range.
Without a requested time range, manual exports and exports with a schedule omit start_time and end_time from the response; other exports return the calculated range.
Returns 400 when the export is paused (enabled is false); turn it on first.
A custom window's end_time is exclusive: a window from Nov 1 to Nov 10 excludes Nov 10. A customers export is a snapshot of the customer list and ignores the window.

### Example Usage

<!-- UsageSnippet language="go" operationID="triggerScheduledTaskRun" method="post" path="/tasks/scheduled/{id}/run" -->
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

    res, err := s.ScheduledTasks.TriggerScheduledTaskRun(ctx, "<id>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.TriggerForceRunResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                     | Type                                                                          | Required                                                                      | Description                                                                   |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `ctx`                                                                         | [context.Context](https://pkg.go.dev/context#Context)                         | :heavy_check_mark:                                                            | The context to use for the request.                                           |
| `id`                                                                          | `string`                                                                      | :heavy_check_mark:                                                            | Scheduled Task ID                                                             |
| `body`                                                                        | [*types.TriggerForceRunRequest](../../models/types/triggerforcerunrequest.md) | :heavy_minus_sign:                                                            | Optional start and end time for custom range                                  |
| `opts`                                                                        | [][dtos.Option](../../models/dtos/option.md)                                  | :heavy_minus_sign:                                                            | The options for this request.                                                 |

### Response

**[*dtos.TriggerScheduledTaskRunResponse](../../models/dtos/triggerscheduledtaskrunresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 404             | application/json     |
| errors.ErrorResponse | 500                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |