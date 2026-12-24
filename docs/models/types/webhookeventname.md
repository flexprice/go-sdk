# WebhookEventName

## Example Usage

```go
import (
	"github.com/flexprice/go-sdk/v2/models/types"
)

value := types.WebhookEventNameSubscriptionCreated

// Open enum: custom values can be created with a direct type cast
custom := types.WebhookEventName("custom_value")
```


## Values

| Name                                                          | Value                                                         |
| ------------------------------------------------------------- | ------------------------------------------------------------- |
| `WebhookEventNameSubscriptionCreated`                         | subscription.created                                          |
| `WebhookEventNameSubscriptionDraftCreated`                    | subscription.draft.created                                    |
| `WebhookEventNameSubscriptionActivated`                       | subscription.activated                                        |
| `WebhookEventNameSubscriptionUpdated`                         | subscription.updated                                          |
| `WebhookEventNameSubscriptionPaused`                          | subscription.paused                                           |
| `WebhookEventNameSubscriptionCancelled`                       | subscription.cancelled                                        |
| `WebhookEventNameSubscriptionResumed`                         | subscription.resumed                                          |
| `WebhookEventNameSubscriptionPlanChanged`                     | subscription.plan_changed                                     |
| `WebhookEventNameSubscriptionPhaseCreated`                    | subscription.phase.created                                    |
| `WebhookEventNameSubscriptionPhaseUpdated`                    | subscription.phase.updated                                    |
| `WebhookEventNameSubscriptionPhaseDeleted`                    | subscription.phase.deleted                                    |
| `WebhookEventNameFeatureCreated`                              | feature.created                                               |
| `WebhookEventNameFeatureUpdated`                              | feature.updated                                               |
| `WebhookEventNameFeatureDeleted`                              | feature.deleted                                               |
| `WebhookEventNameFeatureWalletBalanceAlert`                   | feature.wallet_balance.alert                                  |
| `WebhookEventNameEntitlementCreated`                          | entitlement.created                                           |
| `WebhookEventNameEntitlementUpdated`                          | entitlement.updated                                           |
| `WebhookEventNameEntitlementDeleted`                          | entitlement.deleted                                           |
| `WebhookEventNameCommitmentCreated`                           | commitment.created                                            |
| `WebhookEventNameCommitmentUpdated`                           | commitment.updated                                            |
| `WebhookEventNameCommitmentTerminated`                        | commitment.terminated                                         |
| `WebhookEventNameWorkflowRunCompleted`                        | workflow_run.completed                                        |
| `WebhookEventNameWorkflowRunFailed`                           | workflow_run.failed                                           |
| `WebhookEventNameBillingTermsCreated`                         | billing_terms.created                                         |
| `WebhookEventNameBillingTermsUpdated`                         | billing_terms.updated                                         |
| `WebhookEventNameBillingInstalmentCreated`                    | billing_instalment.created                                    |
| `WebhookEventNameBillingInstalmentUpdated`                    | billing_instalment.updated                                    |
| `WebhookEventNameBillingInstalmentCancelled`                  | billing_instalment.cancelled                                  |
| `WebhookEventNameBillingInstalmentInvoiced`                   | billing_instalment.invoiced                                   |
| `WebhookEventNameWalletCreated`                               | wallet.created                                                |
| `WebhookEventNameWalletUpdated`                               | wallet.updated                                                |
| `WebhookEventNameWalletTerminated`                            | wallet.terminated                                             |
| `WebhookEventNameWalletTransactionCreated`                    | wallet.transaction.created                                    |
| `WebhookEventNameWalletTransactionUpdated`                    | wallet.transaction.updated                                    |
| `WebhookEventNamePaymentCreated`                              | payment.created                                               |
| `WebhookEventNamePaymentUpdated`                              | payment.updated                                               |
| `WebhookEventNamePaymentFailed`                               | payment.failed                                                |
| `WebhookEventNamePaymentAttemptFailed`                        | payment.attempt.failed                                        |
| `WebhookEventNamePaymentAttemptSucceeded`                     | payment.attempt.succeeded                                     |
| `WebhookEventNamePaymentSuccess`                              | payment.success                                               |
| `WebhookEventNamePaymentPending`                              | payment.pending                                               |
| `WebhookEventNameRefundCreated`                               | refund.created                                                |
| `WebhookEventNameRefundSucceeded`                             | refund.succeeded                                              |
| `WebhookEventNameRefundFailed`                                | refund.failed                                                 |
| `WebhookEventNameCustomerCreated`                             | customer.created                                              |
| `WebhookEventNameCustomerUpdated`                             | customer.updated                                              |
| `WebhookEventNameCustomerDeleted`                             | customer.deleted                                              |
| `WebhookEventNameInvoiceUpdateFinalized`                      | invoice.update.finalized                                      |
| `WebhookEventNameInvoiceUpdatePayment`                        | invoice.update.payment                                        |
| `WebhookEventNameInvoiceUpdateVoided`                         | invoice.update.voided                                         |
| `WebhookEventNameInvoiceUpdate`                               | invoice.update                                                |
| `WebhookEventNameInvoicePaymentOverdue`                       | invoice.payment.overdue                                       |
| `WebhookEventNameInvoicePaymentFailed`                        | invoice.payment.failed                                        |
| `WebhookEventNameInvoiceSyncSuccess`                          | invoice.sync.success                                          |
| `WebhookEventNameInvoiceSyncFailed`                           | invoice.sync.failed                                           |
| `WebhookEventNameWalletCreditBalanceDropped`                  | wallet.credit_balance.dropped                                 |
| `WebhookEventNameWalletCreditBalanceRecovered`                | wallet.credit_balance.recovered                               |
| `WebhookEventNameWalletOngoingBalanceDropped`                 | wallet.ongoing_balance.dropped                                |
| `WebhookEventNameWalletOngoingBalanceRecovered`               | wallet.ongoing_balance.recovered                              |
| `WebhookEventNameWalletOngoingBalanceUpdated`                 | wallet.ongoing_balance.updated                                |
| `WebhookEventNameSubscriptionSpendThresholdReached`           | subscription.spend.threshold_reached                          |
| `WebhookEventNameSubscriptionSpendThresholdRecovered`         | subscription.spend.threshold_recovered                        |
| `WebhookEventNameSubscriptionLineItemSpendThresholdReached`   | subscription.line_item_spend.threshold_reached                |
| `WebhookEventNameSubscriptionLineItemSpendThresholdRecovered` | subscription.line_item_spend.threshold_recovered              |
| `WebhookEventNameSubscriptionGroupSpendThresholdReached`      | subscription.group_spend.threshold_reached                    |
| `WebhookEventNameSubscriptionGroupSpendThresholdRecovered`    | subscription.group_spend.threshold_recovered                  |
| `WebhookEventNameEntitlementGrantExhausted`                   | entitlement.grant.exhausted                                   |
| `WebhookEventNameSubscriptionRenewalDue`                      | subscription.renewal.due                                      |
| `WebhookEventNameInvoiceCommunicationTriggered`               | invoice.communication.triggered                               |
| `WebhookEventNameCreditNoteCreated`                           | credit_note.created                                           |
| `WebhookEventNameCreditNoteUpdated`                           | credit_note.updated                                           |
| `WebhookEventNameCheckoutSessionInitiated`                    | checkout.session.initiated                                    |
| `WebhookEventNameCheckoutSessionCompleted`                    | checkout.session.completed                                    |
| `WebhookEventNameCheckoutSessionFailed`                       | checkout.session.failed                                       |
| `WebhookEventNameCheckoutSessionExpired`                      | checkout.session.expired                                      |
| `WebhookEventNameCheckoutSessionCancelled`                    | checkout.session.cancelled                                    |
| `WebhookEventNameMandateConfirmed`                            | mandate.confirmed                                             |
| `WebhookEventNameMandateRejected`                             | mandate.rejected                                              |
| `WebhookEventNameMandateCancelled`                            | mandate.cancelled                                             |
| `WebhookEventNameMandateSetupAttemptFailed`                   | mandate.setup_attempt_failed                                  |
| `WebhookEventNameMandateSetupExpired`                         | mandate.setup_expired                                         |
| `WebhookEventNameEventRejected`                               | event.rejected                                                |
| `WebhookEventNameMarketplaceUsageReportFailed`                | marketplace.usage_report.failed                               |
| `WebhookEventNameMarketplaceUsageReportSucceeded`             | marketplace.usage_report.succeeded                            |
| `WebhookEventNameMarketplaceConnectionAuthFailed`             | marketplace.connection.auth_failed                            |
| `WebhookEventNameMarketplaceUsageFlushCompleted`              | marketplace.usage_flush.completed                             |
| `WebhookEventNameMarketplaceUsageFlushFailed`                 | marketplace.usage_flush.failed                                |
| `WebhookEventNamePriceSyncCompleted`                          | price_sync.completed                                          |
| `WebhookEventNamePriceProductChanged`                         | price.product_changed                                         |