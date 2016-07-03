<h1>HTTP response</h1>HTTP Responses

Routing is the act of redirecting an HTTP url when matching a specific route.
You can use the 'route' method to match one like this :

```php
route('/products/(.*)', function ($req) {
$slug = $req[1];
[...]
});
```

If you want to catch the case when no route have been found.

```php
response_noroute(function() {
response_code(404);
});
```

Or simply redirects to another URL :

```php
redirect('/products');
```
&nbsp;<hr /><h2>redirect</h2>Redirects a user immediately to another page<p><strong>Parameters :</strong></p><ul><li>string $url The URL to look for.</li></ul><hr /><h2>route</h2>Follows a specific HTTP route<p><strong>Parameters :</strong></p><ul><li>string $route The URI route to follow.</li><li>callable|null $callback a callback to follow when the route has been found.1</li><li>array|null $verbs The HTTP method to filter for (GET, POST, PUT, ...), null by default</li></ul><p><strong>Returned value : </strong>bool TRUE if the route has been found, FALSE otherwise.<br /></p><hr /><h2>response\_route</h2><hr /><h2>response\_download\_bytes</h2>Downloads content as a file<p><strong>Parameters :</strong></p><ul><li>string $filename The filename of the downloaded file</li><li>mixed $bytes The content to download</li></ul><hr /><h2>response\_download\_file</h2>Downloads a specific file<p><strong>Parameters :</strong></p><ul><li>string $filePath The filepath on the server to download (unsecure)</li><li>string $filename The filename of the downloaded file</li></ul><p><strong>Returned value : </strong>type<br /></p><hr /><h2>response\_no\_route</h2>Called when no response has been found before.<p><strong>Parameters :</strong></p><ul><li>callable $callback The callback to call for.</li></ul><hr /><h2>response\_code</h2>Sets a response code for the HTTP response<p><strong>Parameters :</strong></p><ul><li>int $code The response code</li></ul><hr /><h2>response\_header</h2>Sets a response header for the HTTP response<p><strong>Parameters :</strong></p><ul><li>string $property</li><li>string $value</li><li>bool $replace Erases the old header if set to TRUE.</li></ul><hr /><h2>response\_throttler\_start</h2>Throttles the HTTP response (generally used by clients to download big files)<p><strong>Parameters :</strong></p><ul><li>array $options
<ul>
<li>downloadRate int The byterate of the throttle : 256*1024 by default (256kb).</li>
<li>burstRate int The burst rate of the throttle : 256*8 by default</li>
<li>burstTimeout int max time for the burst : 15</li>
<li>burstSize int max burst size : 5000</li>
</ul></li></ul>Ends the content that will be throttle<p><strong>Returned value : </strong>string the throttled content<br /></p>