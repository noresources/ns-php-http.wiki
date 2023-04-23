Content Negociation
======================

The `[ContentNegociation](NoreSources\Http\ContentNegociation\ContentNegociator)` class
returns the preferred `Content-*` header values according
the `Accept-*`  header values of a HTTP request and the server supported content formats.

<table>
	<thead>
			<tr>
				<th>Request header</th>
				<th>→</th>
				<th>Response header</th>
			</tr>
	</thead>
	<tbody>
		<tr>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.1">Accept</a>
			</td>
			<td></td>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.17">Content-Type</a>
			</td>
		</tr>
		<tr>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.2">Accept-Charser</a>
			</td>
			<td></td>
			<td>Content-Type `charset` parameter</td>
		</tr>
		<tr>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.3">Accept-Encoding</a>
			</td>
			<td></td>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.11">Content-Encoding</a>
			</td>
		</tr>
		<tr>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.4">Accept-Language</a>
			</td>
			<td></td>
			<td>
				<a href="https://datatracker.ietf.org/doc/html/rfc2616#section-14.12">Content-Language</a>
			</td>
		</tr>
	</tbody>
</table>

## Example

```php
use NoreSources\Http\ContentNegociation\ContentNegociator;
use NoreSources\Http\Header\HeaderField;
use Psr\Http\Message\ServerRequestInterface;

// A router request controller
function handleRequest (ServerRequestInterface $request) 
{
	$supportedMediaTypes = [ 
		 /* List of media types */
		 'application/json',
		 'text/yaml',
		 'text/html'
	];
	$supportedLanguage = [
	 /* List of language tags */
	'fr-FR', 'en-UK', 'en-US'
	];
	$negociator = ContentNegociator::getInstance();
	$negociation = $negociator->negociate($request, [
				HeaderField::CONTENT_TYPE => 	$supportedMediaTypes,
				HeaderField::CONTENT_LANGUAGE => 	$supportedLanguage
	]);

	// Build content according result of negociation
	$content = getResponseContentFor ($negociation);

	// Build response with content and headers
	// returned by negociation
	$response = new TextResponse($content);
	foreach ($negociation as $header => $value)
		$response = $response->withHeader ($header, \strval($value));
	
	return $response;
}
```
## References

* [RFC 2616 Header Field Definitions](https://datatracker.ietf.org/doc/html/rfc2616#section-14)