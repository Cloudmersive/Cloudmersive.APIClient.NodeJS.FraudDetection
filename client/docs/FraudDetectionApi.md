# CloudmersiveFraudDetectionApiClient.FraudDetectionApi

All URIs are relative to *https://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**documentDetectFraud**](FraudDetectionApi.md#documentDetectFraud) | **POST** /fraud-ai/detection/document | AI Fraud Detection for Documents
[**documentDetectFraudAdvanced**](FraudDetectionApi.md#documentDetectFraudAdvanced) | **POST** /fraud-ai/detection/document/advanced | Advanced AI Fraud Detection for Documents


<a name="documentDetectFraud"></a>
# **documentDetectFraud**
> FraudDetectionResult documentDetectFraud(opts)

AI Fraud Detection for Documents

Perform fraud detection and classification on input document and user context.  Input document formats supported include DOCX, PDF, PNG and JPG.

### Example
```javascript
var CloudmersiveFraudDetectionApiClient = require('cloudmersive-fraud-detection-api-client');
var defaultClient = CloudmersiveFraudDetectionApiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveFraudDetectionApiClient.FraudDetectionApi();

var opts = { 
  'inputFile': "/path/to/file.txt" // File | Input document, or photos of a document, to perform fraud detection on
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.documentDetectFraud(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inputFile** | **File**| Input document, or photos of a document, to perform fraud detection on | [optional] 

### Return type

[**FraudDetectionResult**](FraudDetectionResult.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: text/plain, application/json, text/json

<a name="documentDetectFraudAdvanced"></a>
# **documentDetectFraudAdvanced**
> AdvancedFraudDetectionResult documentDetectFraudAdvanced(opts)

Advanced AI Fraud Detection for Documents

Perform advanced fraud detection and classification on input document and user context.  Input document formats supported include DOCX, PDF, PNG and JPG.

### Example
```javascript
var CloudmersiveFraudDetectionApiClient = require('cloudmersive-fraud-detection-api-client');
var defaultClient = CloudmersiveFraudDetectionApiClient.ApiClient.instance;

// Configure API key authorization: Apikey
var Apikey = defaultClient.authentications['Apikey'];
Apikey.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//Apikey.apiKeyPrefix = 'Token';

var apiInstance = new CloudmersiveFraudDetectionApiClient.FraudDetectionApi();

var opts = { 
  'userEmailAddress': "userEmailAddress_example", // String | User email address for context (optional)
  'userEmailAddressVerified': true, // Boolean | True if the user's email address was verified (optional)
  'inputFile': "/path/to/file.txt" // File | Input document, or photos of a document, to perform fraud detection on
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
apiInstance.documentDetectFraudAdvanced(opts, callback);
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **userEmailAddress** | **String**| User email address for context (optional) | [optional] 
 **userEmailAddressVerified** | **Boolean**| True if the user's email address was verified (optional) | [optional] 
 **inputFile** | **File**| Input document, or photos of a document, to perform fraud detection on | [optional] 

### Return type

[**AdvancedFraudDetectionResult**](AdvancedFraudDetectionResult.md)

### Authorization

[Apikey](../README.md#Apikey)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: text/plain, application/json, text/json

