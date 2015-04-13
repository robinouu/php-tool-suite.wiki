<h3>hook_register($name, $callback, $priority)</h3><p>Registers a callback for a specified hook.
</p><ul><li><strong>$name</strong> (<em>string</em>) :  The hook name.</li><li><strong>$callback</strong> (<em>callable</em>) :  A callback that will be executed on hook_do call.</li><li><strong>$priority</strong> (<em>int</em>) :  An optional priority value of execution.</li></ul><h3>hook_do($name, $args)</h3><p>Executes a hook.
Callbacks are sorted by ascendant priority, and stacked by calling order.
</p><ul><li><strong>$name</strong> (<em>string</em>) :  The hook name.</li><li><strong>$args</strong> (<em>mixed</em>) :  Arbitrary arguments that will be passed to each callback</li></ul><p>Returns </p>mixed Hook result values are merged like this :
<ul>
<li>Strings are concatenated each other.</li>
<li>Numeric values are added each other.</li>
<li>Boolean values use the AND logical operation.</li>
<li>Arrays use recursive merging</li>
</ul><h3>hook_unregister($name)</h3><p>Unregisters a hook and the associated callbacks.
</p><ul><li><strong>$name</strong> (<em>string</em>) :  The hook name.</li></ul>