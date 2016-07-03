<h2>file.inc.php</h2>You can write CSV, INI or JSON data files with these methods :<hr /><h3>ini\_load</h3>Loads an INI configuration from file<p><strong>Parameters :</strong></p><ul><li>string $filename</li></ul><p><strong>Returned value : </strong>The parsed INI file.<br /></p><hr /><h3>ini\_save</h3>Saves an INI configuration in file.
Supports for sections.<p><strong>Parameters :</strong></p><ul><li>string $filename</li><li>array $data</li></ul><p><strong>Returned value : </strong>TRUE if the file has been written to the disk, FALSE otherwise.<br /></p><hr /><h3>json\_load</h3>Loads a JSON object from file<p><strong>Parameters :</strong></p><ul><li>string $filename The JSON file path to load</li></ul><p><strong>Returned value : </strong>array The JSON object<br /></p><hr /><h3>json\_save</h3>Saves a JSON object in a file<p><strong>Parameters :</strong></p><ul><li>string $filename The JSON file to save into.</li><li>array $data The data to save. Must be an array.</li></ul><p><strong>Returned value : </strong>TRUE if saved correctly, FALSE otherwise.<br /></p><hr /><h3>csv\_write</h3>Writes a CSV file using array data<p><strong>Parameters :</strong></p><ul><li>string $filepath The csv filepath where to write data</li><li>array $data The datas to write, formatted like this :
<pre>
<code>
$data = array(
array('Row 1, column 1', 'Row 1 column 2'),
array('Row 2, column 1', 'Row 2 column 2')
);
</code>
</pre></li><li>string $columnSeparator The column separator to use. Comma by default.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the file has been wrote. FALSE otherwise.<br /></p><hr /><h3>csv\_load</h3>Loads data from a CSV file<p><strong>Parameters :</strong></p><ul><li>string $filepath The csv filepath to load</li><li>callable $callback An optional callback to use to browse each line. The function takes two parameters :
<ol>
<li>the current line data</li>
<li>the current line number</li>
</ol></li><li>string $columnSeparator The column separator to use. Comma by default.</li></ul><p><strong>Returned value : </strong>array Returns the CSV data.<br /></p>