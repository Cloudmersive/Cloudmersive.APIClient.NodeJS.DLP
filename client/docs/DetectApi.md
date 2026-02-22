# CloudmersiveDlpapiClient.DetectApi

All URIs are relative to *https://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**detectDocument**](DetectApi.md#detectDocument) | **POST** /dlp/detect/document | Detect User Data in Document Image
[**detectDocumentAdvanced**](DetectApi.md#detectDocumentAdvanced) | **POST** /dlp/detect/document/advanced | Detect User Data in Document Image (Advanced)
[**detectText**](DetectApi.md#detectText) | **POST** /dlp/detect/text | Detect User Data in Input Text
[**detectTextAdvanced**](DetectApi.md#detectTextAdvanced) | **POST** /dlp/detect/text/advanced | Detect User Data in Input Text (Advanced)


<a name="detectDocument"></a>
# **detectDocument**
> DlpDetectionResponse detectDocument(opts)

Detect User Data in Document Image

Detects configurable types of user data in a document image (PDF, DOCX, PNG, JPG) using Advanced AI.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.DetectApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpDocumentDetectionRequest() // DlpDocumentDetectionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.detectDocument(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpDocumentDetectionRequest**](DlpDocumentDetectionRequest.md)| Input request | [optional] 

### Return type

[**DlpDetectionResponse**](DlpDetectionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="detectDocumentAdvanced"></a>
# **detectDocumentAdvanced**
> DlpAdvancedDetectionResponse detectDocumentAdvanced(opts)

Detect User Data in Document Image (Advanced)

Detects 29 configurable types of user data including health-related PHI in a document image (PDF, DOCX, PNG, JPG) using Advanced AI.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.DetectApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpAdvancedDocumentDetectionRequest() // DlpAdvancedDocumentDetectionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.detectDocumentAdvanced(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpAdvancedDocumentDetectionRequest**](DlpAdvancedDocumentDetectionRequest.md)| Input request | [optional] 

### Return type

[**DlpAdvancedDetectionResponse**](DlpAdvancedDetectionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="detectText"></a>
# **detectText**
> DlpDetectionResponse detectText(opts)

Detect User Data in Input Text

Detects configurable types of user data in an input text string using Advanced AI.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.DetectApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpDetectionRequest() // DlpDetectionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.detectText(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpDetectionRequest**](DlpDetectionRequest.md)| Input request | [optional] 

### Return type

[**DlpDetectionResponse**](DlpDetectionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

<a name="detectTextAdvanced"></a>
# **detectTextAdvanced**
> DlpAdvancedDetectionResponse detectTextAdvanced(opts)

Detect User Data in Input Text (Advanced)

Detects 29 configurable types of user data including health-related PHI in an input text string using Advanced AI.

### Example
```javascript
var CloudmersiveDlpapiClient = require('cloudmersive-dlpapi-client');
var defaultClient = CloudmersiveDlpapiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveDlpapiClient.DetectApi();

var opts = { 
  'body': new CloudmersiveDlpapiClient.DlpAdvancedDetectionRequest() // DlpAdvancedDetectionRequest | Input request
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.detectTextAdvanced(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**DlpAdvancedDetectionRequest**](DlpAdvancedDetectionRequest.md)| Input request | [optional] 

### Return type

[**DlpAdvancedDetectionResponse**](DlpAdvancedDetectionResponse.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: application/json, text/json, application/_*+json
 - **Accept**: text/plain, application/json, text/json

