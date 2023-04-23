Request body parser middlewares
================================

## Middlewares

### Multi-part form data

PHP has a built-in `multipart/form-data` request body parsing 
capability but it only works with `POST` request

The `[MultipartFormDataRequestBodyParserMiddleware](NoreSources\Http\Server\MultipartFormDataRequestBodyParserMiddleware)` class
mimics the PHP behavior for any request method.

### ns-php-data SerializationManager adapter

The `[SerializationManagerBodyParserMiddleware](NoreSources\Http\Server\SerializationManagerBodyParserMiddleware)` class uses the [noresources/ns-php-data](https://github.com/noresources/ns-php-data) `SerializationManager` to parse various structured text syntax such as
JSON, YAML, CSV etc.

## References

* [PSR-15: HTTP Server Request Handlers](https://www.php-fig.org/psr/psr-15/)
* [noresources/ns-php-data](https://github.com/noresources/ns-php-data)
