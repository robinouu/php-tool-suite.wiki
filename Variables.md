<h2>var.inc.php</h2>Variables (global, session, cookie)

Variables in PHP Tool Suite are handled globally through :
```php
var_set('run', true);
```

You can pass a subkey to your data collection like this :
```php
var_set('db', array('host' => 'localhost'));
var_set('db/host', '127.0.0.1');
```

To get a variable value :
```php
$dbHost = var_get('db/host', 'localhost');  // returns 'localhost' if 'db/host' has not been found in data.
```

If you want to make the variable persistent between requests :
```php
session_var_set('is_logged', true);
session_var_get('is_logged');
```

If you want to set cookie variables :
```php
cookie_var_set(array('name' => 'remember_me', 'value' => true));
cookie_var_get(array('name' => 'remember_be'));
```

Variables will be passed to each function globally, so you won't have issues with data synchronization or passing values between function through the code.<hr /><h3>var_set</h3>Gets the global vars array<p><strong>Returned value : </strong>array The global vars array.<br /></p><hr /><h3>var_set</h3>Sets a variable.<p><strong>Parameters :</strong></p><ul><li>string|array $path The variable path.</li><li>mixed $value The value to insert.</li><li>array $data The referenced data array (if NULL, vars() will be used)</li></ul><p><strong>Returned value : </strong>boolean TRUE if the variable has been set. FALSE otherwise.<br /></p><hr /><h3>var_get</h3>Gets a variable.<p><strong>Parameters :</strong></p><ul><li>string|array $path The variable path.</li><li>mixed $default The value to return if the variable is not set. Can be a callback. NULL by default.</li><li>array $data The context array where to find the variable. By default, and if NULL, vars() will be used.</li></ul><p><strong>Returned value : </strong>mixed The global variable value.<br /></p><hr /><h3>var_append</h3>Appends a key-value pair to a variable.<p><strong>Parameters :</strong></p><ul><li>string|array $path The variable path.</li><li>mixed $value The value to append.</li><li>array $data The reference data array where to append the value. By default, and if NULL, vars() will be used.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the variable has been added. FALSE otherwise.<br /></p><hr /><h3>var_unset</h3>Unsets a variable.<p><strong>Parameters :</strong></p><ul><li>string|array $path The variable path.</li><li>array The context array where to unset the variable. By default, and if NULL, vars() will be used.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the variable has been unset. FALSE otherwise.<br /></p><hr /><h3>session_var_set</h3>Sets a session var.<p><strong>Parameters :</strong></p><ul><li>string|array $path The path where to insert the value.</li><li>mixed $value The value to insert.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the variable has been set. FALSE otherwise.<br /></p><hr /><h3>session_var_unset</h3>Unsets a session var.<p><strong>Parameters :</strong></p><ul><li>string|array $path The path where to delete the variable.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the variable has been unset. FALSE otherwise.<br /></p><hr /><h3>session_var_get</h3>Gets a session variable value.<p><strong>Parameters :</strong></p><ul><li>string|array $path The variable path.</li><li>string|array $default The value to use if the variable is not set.</li></ul><p><strong>Returned value : </strong>mixed The variable value.<br /></p><hr /><h3>set_cookie</h3>Sets a cookie<p><strong>Parameters :</strong></p><ul><li>array $options The cookie options.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the cookie has been correctly set. FALSE otherwise.<br /></p><hr /><h3>get_cookie</h3>Gets a cookie value.<p><strong>Parameters :</strong></p><ul><li>array $options The cookie options.</li></ul><p><strong>Returned value : </strong>mixed The cookie value.<br /></p><hr /><h3>cookie_var_set</h3>Sets a cookie<p><strong>Parameters :</strong></p><ul><li>array $options The cookie options.
<ul>
<li>name string The cookie unique id. Required.</li>
<li>value mixed The value to set. NULL by default.</li>
<li>expireAt null|int Expiration timestamp or NULL if you don't want an expiration date. NULL by default.</li>
<li>path string The cookie uri path. '/' by default.</li>
<li>domain null|string The cookie domain scope. NULL by default.</li>
<li>encryptionKey null|string If mcrypt is loaded, encrypt cookie data using this key. NULL by default.</li>
<li>raw boolean If TRUE, send cookie without URL encoding. FALSE by default.</li>
<li>https boolean The security parameter of your transmission. By default, server_is_secure() is used.</li>
<li>httpOnly boolean If TRUE, the cookie will be only accessible for HTTP connections. FALSE by default.</li>
</ul></li></ul><hr /><h3>cookie_var_get</h3>Gets a cookie value.<p><strong>Parameters :</strong></p><ul><li>array $options The cookie options.
<ul>
<li>name string The cookie unique name </li>
<li>defaultValue mixed The default cookie value. NULL by default.</li>
<li>encryptionKey null|string The encryption key used to decode content. NULL by default.</li>
</ul></li></ul><p><strong>Returned value : </strong>mixed The cookie value.<br /></p>