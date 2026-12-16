# Transactions

## Overview

### Available Operations

* [ListTransactions](#listtransactions) - List transactions
* [ListStatementImports](#liststatementimports) - List statement imports
* [CommitStatementImport](#commitstatementimport) - Import a bank statement
* [PreviewStatementImport](#previewstatementimport) - Preview a bank statement
* [GetStatementImportProgress](#getstatementimportprogress) - Get a statement import's progress
* [RetryStatementMatching](#retrystatementmatching) - Retry matching for a statement's failed lines
* [GetBankTransaction](#getbanktransaction) - Get a bank transaction
* [ConfirmBankTransaction](#confirmbanktransaction) - Confirm a bank transaction
* [IgnoreBankTransaction](#ignorebanktransaction) - Ignore a bank transaction
* [ReopenBankTransaction](#reopenbanktransaction) - Reopen a bank transaction

## ListTransactions

Use to list bank statement lines, newest money first. view picks a tab: needs_review is every pending line, matched is confirmed lines, excluded is ignored lines. q searches the payer, narration and amount; file_sha256 (repeated, from GET /transactions/imports) keeps only those files' lines. expand=summary adds tab counts and per-currency totals, never summed across currencies.

### Example Usage

<!-- UsageSnippet language="go" operationID="listTransactions" method="get" path="/transactions" -->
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

    res, err := s.Transactions.ListTransactions(ctx, dtos.ListTransactionsRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.ListBankTransactionsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                    | Type                                                                         | Required                                                                     | Description                                                                  |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `ctx`                                                                        | [context.Context](https://pkg.go.dev/context#Context)                        | :heavy_check_mark:                                                           | The context to use for the request.                                          |
| `request`                                                                    | [dtos.ListTransactionsRequest](../../models/dtos/listtransactionsrequest.md) | :heavy_check_mark:                                                           | The request object to use for the request.                                   |
| `opts`                                                                       | [][dtos.Option](../../models/dtos/option.md)                                 | :heavy_minus_sign:                                                           | The options for this request.                                                |

### Response

**[*dtos.ListTransactionsResponse](../../models/dtos/listtransactionsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ListStatementImports

Use to list the statement files imported in this environment, newest first, with their lines, the lines still pending and their currencies. Filter GET /transactions by a file with file_sha256.

### Example Usage

<!-- UsageSnippet language="go" operationID="listStatementImports" method="get" path="/transactions/imports" -->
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

    res, err := s.Transactions.ListStatementImports(ctx, nil, nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.ListStatementImportsResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `limit`                                               | `*int64`                                              | :heavy_minus_sign:                                    | Page size, default 50, at most 1000                   |
| `offset`                                              | `*int64`                                              | :heavy_minus_sign:                                    | Offset                                                |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.ListStatementImportsResponse](../../models/dtos/liststatementimportsresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## CommitStatementImport

Use to import a statement after its preview: reads it again with the choices sent and writes its new credits as pending bank transactions, then suggests a customer and invoices for them in the background (poll GET /transactions/imports/{file_sha256}/progress). Rows already imported are skipped. Nothing reaches payments or invoices until a line is confirmed.

### Example Usage

<!-- UsageSnippet language="go" operationID="commitStatementImport" method="post" path="/transactions/imports/commit" -->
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

    res, err := s.Transactions.CommitStatementImport(ctx, dtos.CommitStatementImportRequest{
        File: dtos.CommitStatementImportFile{
            FileName: "example.file",
            Content: example,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StatementImportResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                              | Type                                                                                   | Required                                                                               | Description                                                                            |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `ctx`                                                                                  | [context.Context](https://pkg.go.dev/context#Context)                                  | :heavy_check_mark:                                                                     | The context to use for the request.                                                    |
| `request`                                                                              | [dtos.CommitStatementImportRequest](../../models/dtos/commitstatementimportrequest.md) | :heavy_check_mark:                                                                     | The request object to use for the request.                                             |
| `opts`                                                                                 | [][dtos.Option](../../models/dtos/option.md)                                           | :heavy_minus_sign:                                                                     | The options for this request.                                                          |

### Response

**[*dtos.CommitStatementImportResponse](../../models/dtos/commitstatementimportresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## PreviewStatementImport

Use before importing, to show what importing a statement would do row by row. Reads CSV or .xlsx (the console converts other spreadsheets to .xlsx first), finds the header row, maps the columns and reads the bank account and currency. Rows already imported are marked already_imported. Nothing is stored: to change a choice, send the file again with it.

### Example Usage

<!-- UsageSnippet language="go" operationID="previewStatementImport" method="post" path="/transactions/imports/preview" -->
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

    res, err := s.Transactions.PreviewStatementImport(ctx, dtos.PreviewStatementImportRequest{
        File: dtos.PreviewStatementImportFile{
            FileName: "example.file",
            Content: example,
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.StatementImportResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `request`                                                                                | [dtos.PreviewStatementImportRequest](../../models/dtos/previewstatementimportrequest.md) | :heavy_check_mark:                                                                       | The request object to use for the request.                                               |
| `opts`                                                                                   | [][dtos.Option](../../models/dtos/option.md)                                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*dtos.PreviewStatementImportResponse](../../models/dtos/previewstatementimportresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetStatementImportProgress

Use while an imported statement's lines are being classified, to drive a progress screen: total lines and how many are classified (lines a person already decided count as classified), with counts per classification.

### Example Usage

<!-- UsageSnippet language="go" operationID="getStatementImportProgress" method="get" path="/transactions/imports/{file_sha256}/progress" -->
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

    res, err := s.Transactions.GetStatementImportProgress(ctx, "<value>")
    if err != nil {
        log.Fatal(err)
    }
    if res.StatementImportProgressResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `fileSha256`                                          | `string`                                              | :heavy_check_mark:                                    | The file's file_sha256, from the import response      |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetStatementImportProgressResponse](../../models/dtos/getstatementimportprogressresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## RetryStatementMatching

Use when matching failed for some of an imported statement's lines (classification suggestion_failed), for example because the AI provider was out of credit or slow. Those lines go back to matching under the same 5-minute budget; poll the import's progress until classified equals total. Confirmed, ignored and person-edited lines are left alone. With all_pending, every pending line no person has handled (no customer or split chosen, not confirmed or ignored) goes back to matching, whatever matching made of it. A call with nothing to reset while some lines are still unclassified returns reset 0 and starts a run for them. When the run cannot be started the call fails with 503 and every reset line goes back to what it was, so it can be retried.

### Example Usage

<!-- UsageSnippet language="go" operationID="retryStatementMatching" method="post" path="/transactions/imports/{file_sha256}/retry" -->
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

    res, err := s.Transactions.RetryStatementMatching(ctx, "<value>", nil)
    if err != nil {
        log.Fatal(err)
    }
    if res.RetryStatementMatchingResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `ctx`                                                                                       | [context.Context](https://pkg.go.dev/context#Context)                                       | :heavy_check_mark:                                                                          | The context to use for the request.                                                         |
| `fileSha256`                                                                                | `string`                                                                                    | :heavy_check_mark:                                                                          | The file's file_sha256, from the import response                                            |
| `body`                                                                                      | [*types.RetryStatementMatchingRequest](../../models/types/retrystatementmatchingrequest.md) | :heavy_minus_sign:                                                                          | all_pending: match again every pending line no person handled                               |
| `opts`                                                                                      | [][dtos.Option](../../models/dtos/option.md)                                                | :heavy_minus_sign:                                                                          | The options for this request.                                                               |

### Response

**[*dtos.RetryStatementMatchingResponse](../../models/dtos/retrystatementmatchingresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 403, 404        | application/json     |
| errors.ErrorResponse | 503                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## GetBankTransaction

Use to show one bank statement line: the line as read, what matching suggests, and once confirmed the customer and the split.

### Example Usage

<!-- UsageSnippet language="go" operationID="getBankTransaction" method="get" path="/transactions/{id}" -->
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

    res, err := s.Transactions.GetBankTransaction(ctx, "<id>")
    if err != nil {
        log.Fatal(err)
    }
    if res.BankTransactionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                             | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `ctx`                                                 | [context.Context](https://pkg.go.dev/context#Context) | :heavy_check_mark:                                    | The context to use for the request.                   |
| `id`                                                  | `string`                                              | :heavy_check_mark:                                    | Bank transaction ID                                   |
| `opts`                                                | [][dtos.Option](../../models/dtos/option.md)          | :heavy_minus_sign:                                    | The options for this request.                         |

### Response

**[*dtos.GetBankTransactionResponse](../../models/dtos/getbanktransactionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 404                  | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ConfirmBankTransaction

Use when a person settles which customer a pending line paid and how much goes to each invoice. Pays every invoice in lines through a succeeded offline payment, in one transaction; what the lines leave stays on the bank line as unapplied. Every invoice must be the customer's, finalized, in the line's currency and owe at least its amount. Confirming again with the same customer and lines returns the line; anything else on a confirmed or ignored line is a 409. Confirmed is final.

### Example Usage

<!-- UsageSnippet language="go" operationID="confirmBankTransaction" method="post" path="/transactions/{id}/confirm" -->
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

    res, err := s.Transactions.ConfirmBankTransaction(ctx, "<id>", types.ConfirmBankTransactionRequest{
        Lines: []types.BanktransactionLine{
            types.BanktransactionLine{
                InvoiceID: "<id>",
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.BankTransactionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                  | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `ctx`                                                                                      | [context.Context](https://pkg.go.dev/context#Context)                                      | :heavy_check_mark:                                                                         | The context to use for the request.                                                        |
| `id`                                                                                       | `string`                                                                                   | :heavy_check_mark:                                                                         | Bank transaction ID                                                                        |
| `body`                                                                                     | [types.ConfirmBankTransactionRequest](../../models/types/confirmbanktransactionrequest.md) | :heavy_check_mark:                                                                         | Customer and invoice amounts                                                               |
| `opts`                                                                                     | [][dtos.Option](../../models/dtos/option.md)                                               | :heavy_minus_sign:                                                                         | The options for this request.                                                              |

### Response

**[*dtos.ConfirmBankTransactionResponse](../../models/dtos/confirmbanktransactionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 409             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## IgnoreBankTransaction

Use for money that is not a customer payment (a processor payout, a refund, interest): sets a pending line aside with a reason. Ignoring an ignored line returns it; a confirmed line is a 409.

### Example Usage

<!-- UsageSnippet language="go" operationID="ignoreBankTransaction" method="post" path="/transactions/{id}/ignore" -->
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

    res, err := s.Transactions.IgnoreBankTransaction(ctx, "<id>", types.BankTransactionReasonRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.BankTransactionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `id`                                                                                     | `string`                                                                                 | :heavy_check_mark:                                                                       | Bank transaction ID                                                                      |
| `body`                                                                                   | [types.BankTransactionReasonRequest](../../models/types/banktransactionreasonrequest.md) | :heavy_check_mark:                                                                       | Why                                                                                      |
| `opts`                                                                                   | [][dtos.Option](../../models/dtos/option.md)                                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*dtos.IgnoreBankTransactionResponse](../../models/dtos/ignorebanktransactionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 409             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |

## ReopenBankTransaction

Use to return an ignored line to pending, with a reason. Reopening a pending line returns it; a confirmed line is a 409.

### Example Usage

<!-- UsageSnippet language="go" operationID="reopenBankTransaction" method="post" path="/transactions/{id}/reopen" -->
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

    res, err := s.Transactions.ReopenBankTransaction(ctx, "<id>", types.BankTransactionReasonRequest{})
    if err != nil {
        log.Fatal(err)
    }
    if res.BankTransactionResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `ctx`                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                    | :heavy_check_mark:                                                                       | The context to use for the request.                                                      |
| `id`                                                                                     | `string`                                                                                 | :heavy_check_mark:                                                                       | Bank transaction ID                                                                      |
| `body`                                                                                   | [types.BankTransactionReasonRequest](../../models/types/banktransactionreasonrequest.md) | :heavy_check_mark:                                                                       | Why                                                                                      |
| `opts`                                                                                   | [][dtos.Option](../../models/dtos/option.md)                                             | :heavy_minus_sign:                                                                       | The options for this request.                                                            |

### Response

**[*dtos.ReopenBankTransactionResponse](../../models/dtos/reopenbanktransactionresponse.md), error**

### Errors

| Error Type           | Status Code          | Content Type         |
| -------------------- | -------------------- | -------------------- |
| errors.ErrorResponse | 400, 409             | application/json     |
| errors.APIError      | 4XX, 5XX             | \*/\*                |