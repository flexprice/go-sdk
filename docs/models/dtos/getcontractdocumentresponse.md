# GetContractDocumentResponse


## Fields

| Field                                                    | Type                                                     | Required                                                 | Description                                              |
| -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------- |
| `HTTPMeta`                                               | [types.HTTPMetadata](../../models/types/httpmetadata.md) | :heavy_check_mark:                                       | N/A                                                      |
| `TwoHundredApplicationPdfResponseStream`                 | `io.ReadCloser`                                          | :heavy_minus_sign:                                       | The uploaded file (PDF, PNG or JPG)                      |
| `TwoHundredImagePngResponseStream`                       | `io.ReadCloser`                                          | :heavy_minus_sign:                                       | The uploaded file (PDF, PNG or JPG)                      |
| `TwoHundredImageJpegResponseStream`                      | `io.ReadCloser`                                          | :heavy_minus_sign:                                       | The uploaded file (PDF, PNG or JPG)                      |