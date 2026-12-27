# InvoicesApi

All URIs are relative to *https://api.crm-example.local/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**invoicesGet**](#invoicesget) | **GET** /invoices | Get List of invoices|
|[**invoicesInvoiceIdDelete**](#invoicesinvoiceiddelete) | **DELETE** /invoices/{invoiceId} | Delete invoice|
|[**invoicesInvoiceIdGet**](#invoicesinvoiceidget) | **GET** /invoices/{invoiceId} | Get invoice ID|
|[**invoicesInvoiceIdPatch**](#invoicesinvoiceidpatch) | **PATCH** /invoices/{invoiceId} | Partially renew client invoice|
|[**invoicesInvoiceIdPut**](#invoicesinvoiceidput) | **PUT** /invoices/{invoiceId} | Fully renew client invoice|
|[**invoicesPost**](#invoicespost) | **POST** /invoices | Create invoice|

# **invoicesGet**
> InvoicesGet200Response invoicesGet()


### Example

```typescript
import {
    InvoicesApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let page: number; // (optional) (default to 1)
let limit: number; // (optional) (default to 20)
let clientId: string; // (optional) (default to undefined)
let status: 'draft' | 'sent' | 'paid' | 'overdue' | 'cancelled'; // (optional) (default to undefined)

const { status, data } = await apiInstance.invoicesGet(
    page,
    limit,
    clientId,
    status
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] |  | (optional) defaults to 1|
| **limit** | [**number**] |  | (optional) defaults to 20|
| **clientId** | [**string**] |  | (optional) defaults to undefined|
| **status** | [**&#39;draft&#39; | &#39;sent&#39; | &#39;paid&#39; | &#39;overdue&#39; | &#39;cancelled&#39;**]**Array<&#39;draft&#39; &#124; &#39;sent&#39; &#124; &#39;paid&#39; &#124; &#39;overdue&#39; &#124; &#39;cancelled&#39;>** |  | (optional) defaults to undefined|


### Return type

**InvoicesGet200Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | List of invoices |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoicesInvoiceIdDelete**
> invoicesInvoiceIdDelete()


### Example

```typescript
import {
    InvoicesApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let invoiceId: string; // (default to undefined)

const { status, data } = await apiInstance.invoicesInvoiceIdDelete(
    invoiceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invoiceId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Deleted |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoicesInvoiceIdGet**
> Invoice invoicesInvoiceIdGet()


### Example

```typescript
import {
    InvoicesApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let invoiceId: string; // (default to undefined)

const { status, data } = await apiInstance.invoicesInvoiceIdGet(
    invoiceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invoiceId** | [**string**] |  | defaults to undefined|


### Return type

**Invoice**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Invoice data |  -  |
|**404** | НNot found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoicesInvoiceIdPatch**
> Invoice invoicesInvoiceIdPatch(invoiceInput)


### Example

```typescript
import {
    InvoicesApi,
    Configuration,
    InvoiceInput
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let invoiceId: string; // (default to undefined)
let invoiceInput: InvoiceInput; //

const { status, data } = await apiInstance.invoicesInvoiceIdPatch(
    invoiceId,
    invoiceInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invoiceInput** | **InvoiceInput**|  | |
| **invoiceId** | [**string**] |  | defaults to undefined|


### Return type

**Invoice**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Renewed |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoicesInvoiceIdPut**
> Invoice invoicesInvoiceIdPut(invoiceInput)


### Example

```typescript
import {
    InvoicesApi,
    Configuration,
    InvoiceInput
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let invoiceId: string; // (default to undefined)
let invoiceInput: InvoiceInput; //

const { status, data } = await apiInstance.invoicesInvoiceIdPut(
    invoiceId,
    invoiceInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invoiceInput** | **InvoiceInput**|  | |
| **invoiceId** | [**string**] |  | defaults to undefined|


### Return type

**Invoice**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Renewed |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invoicesPost**
> Invoice invoicesPost(invoiceInput)


### Example

```typescript
import {
    InvoicesApi,
    Configuration,
    InvoiceInput
} from './api';

const configuration = new Configuration();
const apiInstance = new InvoicesApi(configuration);

let invoiceInput: InvoiceInput; //

const { status, data } = await apiInstance.invoicesPost(
    invoiceInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invoiceInput** | **InvoiceInput**|  | |


### Return type

**Invoice**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Invoice created |  -  |
|**400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

