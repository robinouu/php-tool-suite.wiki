<h2>event.inc.php</h2><p>Events</p><hr /><h3>on</h3><p><i>Registers a callback for a specified event.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>callable $callback A callback that will be executed on event_do call.</li><li>int $priority An optional priority value of execution.</li></ul><hr /><h3>trigger</h3><p><i>Executes a event.
Callbacks are sorted by ascendant priority (from -PHP_INT_MAX to PHP_INT_MAX), and stacked by calling order.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>mixed $args Arbitrary arguments that will be passed to each callback</li></ul><p><strong>Returned value : </strong>mixed Hook result values are merged like this :
<ul>
<li>Strings are concatenated each other.</li>
<li>Numeric values are added each other.</li>
<li>Boolean values use the AND logical operation.</li>
<li>Arrays use recursive merging</li>
</ul><br /></p><hr /><h3>off</h3><p><i>Unregisters an event or a specific callback.</i></p><p><strong>Parameters :</strong></p><ul><li>string $name The event name.</li><li>callable $callback A callback that will be unregistered.</li><li>int $priority An optional priority value of execution to search for.</li></ul>