# InvoiceInput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clientId** | **string** |  | [default to undefined]
**number** | **string** |  | [default to undefined]
**currency** | **string** |  | [default to undefined]
**dueDate** | **string** |  | [default to undefined]
**status** | **string** |  | [optional] [default to StatusEnum_Draft]
**items** | [**Array&lt;InvoiceItem&gt;**](InvoiceItem.md) |  | [default to undefined]

## Example

```typescript
import { InvoiceInput } from './api';

const instance: InvoiceInput = {
    clientId,
    number,
    currency,
    dueDate,
    status,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
