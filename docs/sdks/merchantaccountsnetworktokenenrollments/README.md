# MerchantAccounts.NetworkTokenEnrollments

## Overview

### Available Operations

* [create](#create) - Create network token enrollment
* [list](#list) - List network token enrollments
* [get](#get) - Get network token enrollment

## create

Enroll a merchant account with a card scheme for network tokens. A rejection or timeout from the provider is not an HTTP error: the enrollment is returned with a `failed` status and an `error_code`.

### Example Usage

<!-- UsageSnippet language="python" operationID="create_network_token_enrollment" method="post" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments" -->
```python
from gr4vy import Gr4vy
import os


with Gr4vy(
    bearer_auth=os.getenv("GR4VY_BEARER_AUTH"),
) as g_client:

    res = g_client.merchant_accounts.network_token_enrollments.create(merchant_account_id="merchant-12345", request_body={
        "accept_existing_registration": False,
        "scheme": "mastercard",
        "legal_name": "Example Brand Ltd",
        "display_name": "Example Brand",
        "website_url": "https://www.example.com",
    })

    # Handle response
    print(res)

```

### Parameters

| Parameter                                                                                   | Type                                                                                        | Required                                                                                    | Description                                                                                 | Example                                                                                     |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `merchant_account_id`                                                                       | *str*                                                                                       | :heavy_check_mark:                                                                          | The ID of the merchant account.                                                             | merchant-12345                                                                              |
| `request_body`                                                                              | [models.CreateNetworkTokenEnrollmentBody](../../models/createnetworktokenenrollmentbody.md) | :heavy_check_mark:                                                                          | N/A                                                                                         |                                                                                             |
| `retries`                                                                                   | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                            | :heavy_minus_sign:                                                                          | Configuration to override the default retry behavior of the client.                         |                                                                                             |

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

## list

List the network token enrollments of a merchant account, newest first.

### Example Usage

<!-- UsageSnippet language="python" operationID="list_network_token_enrollments" method="get" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments" -->
```python
from gr4vy import Gr4vy
import os


with Gr4vy(
    bearer_auth=os.getenv("GR4VY_BEARER_AUTH"),
) as g_client:

    res = g_client.merchant_accounts.network_token_enrollments.list(merchant_account_id="merchant-12345", limit=20)

    while res is not None:
        # Handle items

        res = res.next()

```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    | Example                                                                                                        |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `merchant_account_id`                                                                                          | *str*                                                                                                          | :heavy_check_mark:                                                                                             | The ID of the merchant account.                                                                                | merchant-12345                                                                                                 |
| `cursor`                                                                                                       | *OptionalNullable[str]*                                                                                        | :heavy_minus_sign:                                                                                             | A pointer to the page of results to return.                                                                    | ZXhhbXBsZTE                                                                                                    |
| `limit`                                                                                                        | *Optional[int]*                                                                                                | :heavy_minus_sign:                                                                                             | The maximum number of items that are returned.                                                                 | 20                                                                                                             |
| `scheme`                                                                                                       | List[[models.CardScheme](../../models/cardscheme.md)]                                                          | :heavy_minus_sign:                                                                                             | Filters the results to only the enrollments that have a `scheme` that matches with any of the provided values. | [<br/>"visa"<br/>]                                                                                             |
| `status`                                                                                                       | List[[models.NetworkTokenEnrollmentStatus](../../models/networktokenenrollmentstatus.md)]                      | :heavy_minus_sign:                                                                                             | Filters the results to only the enrollments that have a `status` that matches with any of the provided values. | [<br/>"succeeded"<br/>]                                                                                        |
| `retries`                                                                                                      | [Optional[utils.RetryConfig]](../../models/utils/retryconfig.md)                                               | :heavy_minus_sign:                                                                                             | Configuration to override the default retry behavior of the client.                                            |                                                                                                                |

### Response

**[models.ListNetworkTokenEnrollmentsResponse](../../models/listnetworktokenenrollmentsresponse.md)**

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