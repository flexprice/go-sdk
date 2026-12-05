# ResumeSubscriptionRequest

Resumes a paused subscription now. No invoice is raised: the period's invoice carries on and is billed at the period end.


## Fields

| Field                                                           | Type                                                            | Required                                                        | Description                                                     |
| --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- | --------------------------------------------------------------- |
| `Metadata`                                                      | map[string]`string`                                             | :heavy_minus_sign:                                              | Metadata merged into the pause<br/>@Example {"resumed_by": "admin"} |