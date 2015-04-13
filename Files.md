<h3>csv_write($filepath, $data, $columnSeparator)</h3><p>Writes a CSV file using array data
</p><ul><li><strong>$filepath</strong> (<em>string</em>) :  The csv filepath where to write data</li><li><strong>$data</strong> (<em>array</em>) :  The datas to write, formatted like this :
<pre>
<code>
$data = array(
array('Row 1, column 1', 'Row 1 column 2'),
array('Row 2, column 1', 'Row 2 column 2')
);
</code>
</pre></li><li><strong>$columnSeparator</strong> (<em>string</em>) :  The column separator to use. Comma by default.</li></ul><p>Returns </p>boolean TRUE if the file has been wrote. FALSE otherwise.<h3>csv_load($filepath, $callback, $ignoreFirstLine, $columnSeparator)</h3><p>Loads data from a CSV file
</p><ul><li><strong>$filepath</strong> (<em>string</em>) :  The csv filepath to load</li><li><strong>$callback</strong> (<em>callable</em>) :  An optional callback to use to browse each line. The function takes two parameters :
<ol>
<li>the current line data</li>
<li>the current line number</li>
</ol></li><li><strong>$ignoreFirstLine</strong> (<em>boolean</em>) :  Set it to TRUE if you want to ignore the first line, that generally give column information.</li><li><strong>$columnSeparator</strong> (<em>string</em>) :  The column separator to use. Comma by default.</li></ul><p>Returns </p>array Returns the CSV data.