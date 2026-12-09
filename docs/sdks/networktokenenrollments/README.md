# MerchantAccounts.NetworkTokenEnrollments

## Overview

### Available Operations

* [get](#get) - Get network token enrollment

## get

Get a network token enrollment of a merchant account.

### Example Usage

<!-- UsageSnippet language="python" operationID="get_network_token_enrollment" method="get" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments/{network_token_enrollment_id}" -->
```python
from gr4vy import Gr4vy
import os


with Gr4vy(
    bearer_auth=os.getenv("GR4VY_BEARER_AUTH"),
) as g_client:

    res = g_client.merchant_accounts.network_token_enrollments.get(merchant_account_id="merchant-12345", network_token_enrollment_id="b0a3c3f2-6a8e-4d2e-9a43-1f6f3b1c2d10")

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                           | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `merchant_account_id`                                               | *str*                                                               | :heavy_check_mark:                                                  | The ID of the merchant account.                                     | merchant-12345                                                      |
| `network_token_enrollment_id`                                       | *str*                                                               | :heavy_check_mark:                                                  | The ID of the network token enrollment.                             | b0a3c3f2-6a8e-4d2e-9a43-1f6f3b1c2d10                                |
| `retries`                                                           | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)    | :heavy_minus_sign:                                                  | Configuration to override the default retry behavior of the client. |                                                                     |

### Response

**[models.NetworkTokenEnrollment](../../models/networktokenenrollment.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| errors.Error400            | 400                        | application/json           |
| errors.Error401            | 401                        | application/json           |
| errors.Error403            | 403                        | application/json           |
| errors.Error404            | 404                        | application/json           |
| errors.Error405            | 405                        | application/json           |
| errors.Error409            | 409                        | application/json           |
| errors.HTTPValidationError | 422                        | application/json           |
| errors.Error425            | 425                        | application/json           |
| errors.Error429            | 429                        | application/json           |
| errors.Error500            | 500                        | application/json           |
| errors.Error502            | 502                        | application/json           |
| errors.Error504            | 504                        | application/json           |
| errors.APIError            | 4XX, 5XX                   | \*/\*                      |