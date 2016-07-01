<h2>log.inc.php</h2>Logging system

PHP Tool Suite logging system is flexible, you just have to register for the current log handlers (that are basically callable methods)
and use log_var to log an information into the loggers.

PTS comes with one default logger that logs to the standard output.

But you can define a new file logger
```php
log_add_handler('fileLogger', function ($data) {
file_put_contents(date('Y-m-d').'.log', date('H:i:s') . ' - '  . $data, FILE_APPEND);
});
```

You then just use the log_var method as you want
```php
log_var('foo', 'bar', array('foo', 'bar'), 5, 5E19, function () { return false; }, false);
```
&nbsp;<hr /><h3>log_add_handler</h3>Handles the datas that are injected through log methods.
You can create advanced log files, or inline ones.<p><strong>Parameters :</strong></p><ul><li>string $name The name of the log handler</li><li>callable $callback The callback to use when having data from logger.</li></ul><p><strong>Returned value : </strong>TRUE if succeed, FALSE otherwhise.<br /></p><hr /><h3>log_remove_handler</h3>Removes an handler from the log callbacks by name<p><strong>Parameters :</strong></p><ul><li>string $name The name of the log handler</li></ul><p><strong>Returned value : </strong>TRUE if succeed, FALSE otherwhise.<br /></p><hr /><h3>log_var</h3>Logs a variable in the shell or in HTML format (it uses is_cli() internally)<p><strong>Returned value : </strong>type<br /></p>