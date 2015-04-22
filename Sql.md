<h3>sql_connect($options)</h3><p>Connects to an SQL database using PDO, or return the current PDO object if already connected
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>db string The SQL database to connect to.</li>
<li>user string The SQL username. 'root' by default.</li>
<li>pass string The user password. Empty by default.</li>
<li>charset string The connection charset to use. 'utf8' by default.</li>
</ul></li></ul><p>Returns </p>mixed The PDO object used for the connection or FALSE if the connection could not be established.<h3>sql_disconnect()</h3><p>Disconnects from the SQL connection started with sql_connect()
</p><p>Returns </p>boolean TRUE if the connection has been unset. FALSE otherwise.<h3>sql_prefix()</h3><p>Returns the current table prefix.
</p><p>Returns </p>string The current table prefix.<h3>sql_query($query, $values, $fetchMode)</h3><p>Queries the database.
</p><ul><li><strong>$query</strong> (<em>string</em>) :  The query string to execute on the current database.</li><li><strong>$values</strong> (<em>array</em>) :  The values to prepare. See</li><li><strong>$fetchMode</strong> (<em>int</em>) :  The PDO fetch mode. Default to PDO::FETCH_ASSOC.</li></ul><p>Returns </p>mixed The actual result of the query, or a boolean result if $fetchMode is NULL.<h3>sql_last_id()</h3><p>Returns the last auto-incremented field inserted in database.
</p><p>Returns </p>int The last auto-incremented field inserted in database.<h3>sql_insert($table, $fields)</h3><p>Inserts a row in database.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table name where to insert data. It will be automatically prefixed.</li><li><strong>$fields</strong> (<em>array</em>) :  An associative array containing the data to insert
<pre><code>array('column1' => 'value1', 'column2' => 'value2')</code></pre></li></ul><p>Returns </p>boolean TRUE if the data has been inserted in the table. FALSE otherwise.<h3>sql_update($table, $fields, $where)</h3><p>Updates a row in database.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table name where to insert data. It will be automatically prefixed.</li><li><strong>$fields</strong> (<em>array</em>) :  An associative array containing the columns to update
<pre><code>array('column1' => 'value1', 'column2' => 'value2')</code></pre></li><li><strong>$where</strong> (<em>array</em>) :  An optional filter. See sql_where() for usage.</li></ul><p>Returns </p>boolean TRUE if the data has been updated in the table. FALSE otherwise.<h3>sql_delete_table($table)</h3><p>Deletes a table.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table to delete. It will be automatically prefixed.</li></ul><p>Returns </p>boolean TRUE if the table has been deleted. FALSE otherwise.<h3>sql_delete_tables($foreignKeyCheck, $table)</h3><p>Deletes multiple tables.
</p><ul><li><strong>$foreignKeyCheck</strong> (<em>boolean</em>) :  By default, and if set to FALSE, foreign key checks will be ignored.</li><li><strong>$table</strong> (<em>array</em>) :  The tables to delete. They will be automatically prefixed. By default, and if set to NULL, all tables are deleted.</li></ul><p>Returns </p>boolean TRUE if the tables have been deleted. FALSE otherwise.