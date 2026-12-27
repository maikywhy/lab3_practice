# ClientsApi

All URIs are relative to *https://api.crm-example.local/v1*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**clientsClientIdDelete**](#clientsclientiddelete) | **DELETE** /clients/{clientId} | Delete client|
|[**clientsClientIdGet**](#clientsclientidget) | **GET** /clients/{clientId} | Get client ID|
|[**clientsClientIdPatch**](#clientsclientidpatch) | **PATCH** /clients/{clientId} | Partially renew client data|
|[**clientsClientIdPut**](#clientsclientidput) | **PUT** /clients/{clientId} | Fully renew client data|
|[**clientsGet**](#clientsget) | **GET** /clients | Get Client list|
|[**clientsPost**](#clientspost) | **POST** /clients | Create new client|

# **clientsClientIdDelete**
> clientsClientIdDelete()


### Example

```typescript
import {
    ClientsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let clientId: string; // (default to undefined)

const { status, data } = await apiInstance.clientsClientIdDelete(
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientId** | [**string**] |  | defaults to undefined|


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

# **clientsClientIdGet**
> Client clientsClientIdGet()


### Example

```typescript
import {
    ClientsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let clientId: string; // (default to undefined)

const { status, data } = await apiInstance.clientsClientIdGet(
    clientId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientId** | [**string**] |  | defaults to undefined|


### Return type

**Client**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Client data |  -  |
|**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **clientsClientIdPatch**
> Client clientsClientIdPatch(clientInput)


### Example

```typescript
import {
    ClientsApi,
    Configuration,
    ClientInput
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let clientId: string; // (default to undefined)
let clientInput: ClientInput; //

const { status, data } = await apiInstance.clientsClientIdPatch(
    clientId,
    clientInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientInput** | **ClientInput**|  | |
| **clientId** | [**string**] |  | defaults to undefined|


### Return type

**Client**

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

# **clientsClientIdPut**
> Client clientsClientIdPut(clientInput)


### Example

```typescript
import {
    ClientsApi,
    Configuration,
    ClientInput
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let clientId: string; // (default to undefined)
let clientInput: ClientInput; //

const { status, data } = await apiInstance.clientsClientIdPut(
    clientId,
    clientInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientInput** | **ClientInput**|  | |
| **clientId** | [**string**] |  | defaults to undefined|


### Return type

**Client**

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

# **clientsGet**
> ClientsGet200Response clientsGet()


### Example

```typescript
import {
    ClientsApi,
    Configuration
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let page: number; // (optional) (default to 1)
let limit: number; // (optional) (default to 20)
let search: string; // (optional) (default to undefined)
let status: 'active' | 'inactive' | 'lead'; // (optional) (default to undefined)

const { status, data } = await apiInstance.clientsGet(
    page,
    limit,
    search,
    status
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **page** | [**number**] |  | (optional) defaults to 1|
| **limit** | [**number**] |  | (optional) defaults to 20|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **status** | [**&#39;active&#39; | &#39;inactive&#39; | &#39;lead&#39;**]**Array<&#39;active&#39; &#124; &#39;inactive&#39; &#124; &#39;lead&#39;>** |  | (optional) defaults to undefined|


### Return type

**ClientsGet200Response**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Client list |  -  |
|**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **clientsPost**
> Client clientsPost(clientInput)


### Example

```typescript
import {
    ClientsApi,
    Configuration,
    ClientInput
} from './api';

const configuration = new Configuration();
const apiInstance = new ClientsApi(configuration);

let clientInput: ClientInput; //

const { status, data } = await apiInstance.clientsPost(
    clientInput
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientInput** | **ClientInput**|  | |


### Return type

**Client**

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Client created |  -  |
|**400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

