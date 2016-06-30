<h2>event.inc.php</h2><p>Events<br />
<br />
Triggering an event and merge event results :<br />
<br />
```php<br />
on('event', function (){<br />
return 'a';<br />
}, 1);<br />
on('event', function (){<br />
return 'b';<br />
));<br />
<br />
trigger('event'); // returns 'ba';<br />
```<br />
<br />
The result of the trigger depends on the return types of the callbacks.<br />
If the results are arrays, we merge each other.<br />
If they are strings, we concatenate them<br />
It they are booleans, we do AND operation on them<br />
If they are numerics, we do ADD operation on them</p><hr /><h3>on</h3><p><i>Registers a callback for a specified event.<br />
```php<br />
on('event', function (){<br />
return 'a';<br />
}, 1);<br />
```<br />
You can also pass multiple variables to your callback.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>callable $callback A callback that will be executed on event_do call.</li><li>int $priority An optional priority value of execution.</li></ul><hr /><h3>trigger</h3><p><i>Executes a event.<br />
<br />
```php<br />
on('error', function ($err) { print '[Error] ' . $err; die; })<br />
trigger('error', 'Division by zero.');<br />
```<br />
<br />
Callbacks are sorted by ascendant priority (from -PHP_INT_MAX to PHP_INT_MAX), and stacked by calling order.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>mixed $args Arbitrary arguments that will be passed to each callback</li></ul><p><strong>Returned value : </strong>mixed Hook result values are merged like this :
<ul>
<li>Strings are concatenated each other.</li>
<li>Numeric values are added each other.</li>
<li>Boolean values use the AND logical operation.</li>
<li>Arrays use recursive merging</li>
</ul><br /></p><hr /><h3>off</h3><p><i>Unregisters an event or a specific callback.<br />
<br />
```php<br />
on('error', $errFunc = function () { }, 1);<br />
<br />
off('error', null, 1);<br />
off('error', $errorFunc);<br />
off('error');<br />
```<br />
<br />
You can unregister callbacks by priority, or by a specific callback, or by name.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>callable $callback A callback that will be unregistered.</li><li>int $priority An optional priority value of execution to search for.</li></ul>