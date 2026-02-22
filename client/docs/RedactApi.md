# CloudmersiveDlpapiClient.RedactApi

All URIs are relative to *https://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**redactDocument**](RedactApi.md#redactDocument) | **POST** /dlp/redact/document | Redact User Data in Document
[**redactDocumentAdvanced**](RedactApi.md#redactDocumentAdvanced) | **POST** /dlp/redact/document/advanced | Redact User Data in Document (Advanced)
[**redactText**](RedactApi.md#redactText) | **POST** /dlp/redact/text | Redact User Data in Input Text
[**redactTextAdvanced**](RedactApi.md#redactTextAdvanced) | **POST** /dlp/redact/text/advanced | Redact User Data in Input Text (Advanced)


<a name="redactDocument"></a>
# **redactDocument**
> DlpDocumentRedactionResponse redactDocument(opts)

Redact User Data in Document

Detects and redacts configurable types of user data in a document (PDF, DOCX, PNG, JPG) using Advanced AI. Rasterizes document pages, detects PII regions using a grid-overlay approach, blurs those regions, and returns a rasterized PDF.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.RedactApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpDocumentRedactionRequest() // DlpDocumentRedactionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.redactDocument(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpDocumentRedactionRequest**](DlpDocumentRedactionRequest.md)| Input request | [optional] 

### Return type

[**DlpDocumentRedactionResponse**](DlpDocumentRedactionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="redactDocumentAdvanced"></a>
# **redactDocumentAdvanced**
> DlpAdvancedDocumentRedactionResponse redactDocumentAdvanced(opts)

Redact User Data in Document (Advanced)

Detects and redacts 35 configurable types of user data including health-related PHI in a document (PDF, DOCX, PNG, JPG) using Advanced AI. Rasterizes document pages, detects PII regions using a row-overlay approach, redacts those regions, and returns a rasterized PDF.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.RedactApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpAdvancedDocumentRedactionRequest() // DlpAdvancedDocumentRedactionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.redactDocumentAdvanced(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpAdvancedDocumentRedactionRequest**](DlpAdvancedDocumentRedactionRequest.md)| Input request | [optional] 

### Return type

[**DlpAdvancedDocumentRedactionResponse**](DlpAdvancedDocumentRedactionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="redactText"></a>
# **redactText**
> DlpRedactionResponse redactText(opts)

Redact User Data in Input Text

Detects and redacts configurable types of user data in an input text string using Advanced AI. First detects PII, then redacts disallowed types by either deleting them or replacing them with asterisks.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.RedactApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpRedactionRequest() // DlpRedactionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.redactText(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpRedactionRequest**](DlpRedactionRequest.md)| Input request | [optional] 

### Return type

[**DlpRedactionResponse**](DlpRedactionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="redactTextAdvanced"></a>
# **redactTextAdvanced**
> DlpAdvancedRedactionResponse redactTextAdvanced(opts)

Redact User Data in Input Text (Advanced)

Detects and redacts 34 configurable types of user data including health-related PHI in an input text string using Advanced AI. First detects PII, then redacts disallowed types by either deleting them or replacing them with asterisks.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.RedactApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpAdvancedRedactionRequest() // DlpAdvancedRedactionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.redactTextAdvanced(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpAdvancedRedactionRequest**](DlpAdvancedRedactionRequest.md)| Input request | [optional] 

### Return type

[**DlpAdvancedRedactionResponse**](DlpAdvancedRedactionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

