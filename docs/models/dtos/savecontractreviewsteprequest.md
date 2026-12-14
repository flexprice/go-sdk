# SaveContractReviewStepRequest


## Fields

| Field                                                                              | Type                                                                               | Required                                                                           | Description                                                                        |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `ID`                                                                               | `string`                                                                           | :heavy_check_mark:                                                                 | Contract ID                                                                        |
| `Step`                                                                             | [dtos.Step](../../models/dtos/step.md)                                             | :heavy_check_mark:                                                                 | Review step                                                                        |
| `Body`                                                                             | [types.SaveContractReviewRequest](../../models/types/savecontractreviewrequest.md) | :heavy_check_mark:                                                                 | Step edits                                                                         |