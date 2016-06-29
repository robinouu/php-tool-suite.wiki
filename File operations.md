<h2>file.inc.php</h2><p>File</p><hr /><h3>json_load</h3><p><i>Loads&nbsp;a&nbsp;JSON&nbsp;object&nbsp;from&nbsp;file</i></p><p><strong>Parameters :</strong></p><ul><li>string $filename The JSON file path to load</li></ul><p><strong>Returned value : </strong>array The JSON object<br /></p><hr /><h3>json_save</h3><p><i>Saves&nbsp;a&nbsp;JSON&nbsp;object&nbsp;in&nbsp;a&nbsp;file</i></p><p><strong>Parameters :</strong></p><ul><li>string $filename The JSON file to save into.</li><li>array $data The data to save. Must be an array.</li></ul><p><strong>Returned value : </strong>TRUE if saved correctly, FALSE otherwise.<br /></p><hr /><h3>csv_write</h3><p><i>Writes&nbsp;a&nbsp;CSV&nbsp;file&nbsp;using&nbsp;array&nbsp;data</i></p><p><strong>Parameters :</strong></p><ul><li>string $filepath The csv filepath where to write data</li><li>array $data The datas to write, formatted like this :
<pre>
<code>
$data = array(
array('Row 1, column 1', 'Row 1 column 2'),
array('Row 2, column 1', 'Row 2 column 2')
);
</code>
</pre></li><li>string $columnSeparator The column separator to use. Comma by default.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the file has been wrote. FALSE otherwise.<br /></p><hr /><h3>csv_load</h3><p><i>Loads&nbsp;data&nbsp;from&nbsp;a&nbsp;CSV&nbsp;file</i></p><p><strong>Parameters :</strong></p><ul><li>string $filepath The csv filepath to load</li><li>callable $callback An optional callback to use to browse each line. The function takes two parameters :
<ol>
<li>the current line data</li>
<li>the current line number</li>
</ol></li><li>string $columnSeparator The column separator to use. Comma by default.</li></ul><p><strong>Returned value : </strong>array Returns the CSV data.<br /></p>