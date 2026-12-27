# Org.OpenAPITools.Model.CartProxyCall

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**HttpMethod** | **string** | HTTP method of the request to the platform. | 
**Path** | **string** | Path of the resource, relative to the root of the API of the platform. The store address and the credentials of the connection are added by API2Cart. | 
**Query** | [**List&lt;CartProxyCallQueryInner&gt;**](CartProxyCallQueryInner.md) | Query string parameters of the request to the platform, in the order they are sent. API2Cart encodes the names and the values; the query string they make may be up to 8000 bytes. | [optional] 
**Body** | **string** | Body of the request to the platform, as a string. | [optional] 
**PlatformApiVersion** | **string** | Version of the API of the platform the request is sent to. By default, the version the integration works with. | [optional] 
**IdempotencyKey** | **string** | A unique identifier associated with a specific request. Repeated requests with the same &lt;strong&gt;idempotency_key&lt;/strong&gt; return a cached response without re-executing the business logic. &lt;strong&gt;Please note that the cache lifetime is 15 minutes.&lt;/strong&gt; | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

