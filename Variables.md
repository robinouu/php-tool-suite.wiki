<h3>var_set($path, $value, $data)</h3><p>Sets a global var.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The variable path.</li><li><strong>$value</strong> (<em>mixed</em>) :  The value to insert.</li><li><strong>$data</strong> (<em>array</em>) :  The reference data array (if NULL, $_GLOBALS will be used)</li></ul><p>Returns </p>boolean TRUE if the variable has been set. FALSE otherwise.<h3>var_get($path, $default, $data)</h3><p>Gets a global variable.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The variable path.</li><li><strong>$default</strong> (<em>mixed</em>) :  The value to return if the variable is not set. Can be a callback. NULL by default.</li><li><strong>$data</strong> (<em>array</em>) :  The context array where to find the variable. By default, and if NULL, $_GLOBALS will be used.</li></ul><p>Returns </p>mixed The global variable value.<h3>var_append($path, $key, $value, $data)</h3><p>Appends a key-value pair to a global variable.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The variable path.</li><li><strong>$key</strong> (<em>string</em>) :  The associative key to append.</li><li><strong>$value</strong> (<em>mixed</em>) :  The associative value to append.</li><li><strong>$data</strong> (<em>array</em>) :  The reference data array where to append the value. By default, and if NULL, $_GLOBALS will be used.</li></ul><p>Returns </p>boolean TRUE if the variable has been added. FALSE otherwise.<h3>var_unset($path)</h3><p>Unsets a global variable.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The variable path.</li></ul><p>Returns </p>boolean TRUE if the variable has been unset. FALSE otherwise.<h3>session_var_set($path, $value)</h3><p>Sets a session var.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The path where to insert the value.</li><li><strong>$value</strong> (<em>mixed</em>) :  The value to insert.</li></ul><p>Returns </p>boolean TRUE if the variable has been set. FALSE otherwise.<h3>session_var_unset($path)</h3><p>Unsets a session var.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The path where to delete the variable.</li></ul><p>Returns </p>boolean TRUE if the variable has been unset. FALSE otherwise.<h3>session_var_get($path, $default)</h3><p>Gets a session variable value.

</p><ul><li><strong>$path</strong> (<em>string|array</em>) :  The variable path.</li><li><strong>$default</strong> (<em>string|array</em>) :  The value to use if the variable is not set.</li></ul><p>Returns </p>mixed The variable value.<h3>set_cookie($options)</h3><p>Sets a cookie

</p><ul><li><strong>$options</strong> (<em>array</em>) :  The cookie options.</li></ul><p>Returns </p>boolean TRUE if the cookie has been correctly set. FALSE otherwise.<h3>get_cookie($options)</h3><p>Gets a cookie value.

</p><ul><li><strong>$options</strong> (<em>array</em>) :  The cookie options.</li></ul><p>Returns </p>mixed The cookie value.<h3>cookie_var_set($options)</h3><p>Sets a cookie

</p><ul><li><strong>$options</strong> (<em>array</em>) :  The cookie options.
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
</ul></li></ul><h3>cookie_var_get($options)</h3><p>Gets a cookie value.

</p><ul><li><strong>$options</strong> (<em>array</em>) :  The cookie options.
<ul>
<li>name string The cookie unique name </li>
<li>defaultValue mixed The default cookie value. NULL by default.</li>
<li>encryptionKey null|string The encryption key used to decode content. NULL by default.</li>
</ul></li></ul><p>Returns </p>mixed The cookie value.<h3>contextify($context)</h3><p>Adds a global context to all next variable accessor calls

</p><ul><li><strong>$context</strong> (<em>string|array</em>) :  The path of the context. NULL by default.</li></ul>