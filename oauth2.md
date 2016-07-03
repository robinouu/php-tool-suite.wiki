<h1>OAuth2</h1><hr /><h2>oauth\_connect</h2>Connects to an OAuth authentication endpoint<p><strong>Parameters :</strong></p><ul><li>array $options
<ul>
<li>clientID string The client OAuth ID</li>
<li>redirectTo string An URL to call back.</li>
<li>parameters array Additional parameters transmitted to the OAuth endpoint.</li>
</ul></li></ul><hr /><h2>oauth\_token</h2>Authenticates the user using an authorization code<p><strong>Parameters :</strong></p><ul><li>array &$options
<ul>
<li>code string The code sent by the oauth_connect response</li>
<li>redirectTo string The URL to call back</li>
<li>parameters array Additional parameters transmitted to the OAuth endpoint.</li>
</ul></li></ul><p><strong>Returned value : </strong>string The result of the request<br /></p><hr /><h2>oauth\_signature</h2>Generates a signature for the OAuth protocol<p><strong>Parameters :</strong></p><ul><li>string $url The URL to fetch</li><li>array $params Additional URL parameters</li><li>string $clientID The client OAuth ID</li><li>string $clientSecret The client OAuth secret phrase</li><li>string $http_method The request method (POST by default, can be GET/POST)</li></ul><p><strong>Returned value : </strong>The HMAC signature for that request<br /></p>Requests an URL using OAuth protocol<p><strong>Parameters :</strong></p><ul><li>string $url</li><li>array $params Additional parameters to the URL</li><li>string $verb HTTP method to use (POST by default, can be GET/POST)</li><li>array $headers Additional HTTP headers</li></ul><p><strong>Returned value : </strong>array $json A JSON object returned by the server.<br /></p>