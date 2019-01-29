# SwaggerClient::BooksApi

All URIs are relative to *https://tanzaku.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_book**](BooksApi.md#get_book) | **GET** /books/{book_id} | 作品詳細
[**post_comment**](BooksApi.md#post_comment) | **POST** /books/{book_id}/comment | ビューワー（書籍最終ページ）


# **get_book**
> InlineResponse2002 get_book(book_id)

作品詳細

作品詳細画面用

### Example
```ruby
# load the gem
require 'swagger_client'
# setup authorization
SwaggerClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['api_key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  #config.api_key_prefix['api_key'] = 'Bearer'
end

api_instance = SwaggerClient::BooksApi.new

book_id = 56 # Integer | Book ID


begin
  #作品詳細
  result = api_instance.get_book(book_id)
  p result
rescue SwaggerClient::ApiError => e
  puts "Exception when calling BooksApi->get_book: #{e}"
end
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **book_id** | **Integer**| Book ID | 

### Return type

[**InlineResponse2002**](InlineResponse2002.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined



# **post_comment**
> post_comment(book_id, comment)

ビューワー（書籍最終ページ）

コメントを送信

### Example
```ruby
# load the gem
require 'swagger_client'

api_instance = SwaggerClient::BooksApi.new

book_id = 56 # Integer | Story ID

comment = 'comment_example' # String | Stamp ID


begin
  #ビューワー（書籍最終ページ）
  api_instance.post_comment(book_id, comment)
rescue SwaggerClient::ApiError => e
  puts "Exception when calling BooksApi->post_comment: #{e}"
end
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **book_id** | **Integer**| Story ID | 
 **comment** | **String**| Stamp ID | 

### Return type

nil (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined



