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
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table name where to insert data. It will automatically be prefixed.</li><li><strong>$fields</strong> (<em>array</em>) :  An associative array containing the data to insert
<pre><code>array('column1' => 'value1', 'column2' => 'value2')</code></pre></li></ul><p>Returns </p>boolean TRUE if the data has been inserted in the table. FALSE otherwise.<h3>sql_update($table, $fields, $where)</h3><p>Updates rows in database.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table name where to insert data. It will automatically be prefixed.</li><li><strong>$fields</strong> (<em>array</em>) :  An associative array containing the columns to update
<pre><code>array('column1' => 'value1', 'column2' => 'value2')</code></pre></li><li><strong>$where</strong> (<em>string</em>) :  An optional SQL filter. You can use sql_logic() to prepare your conditions.</li></ul><p>Returns </p>boolean TRUE if the data has been updated in the table. FALSE otherwise.<h3>sql_delete($table, $where)</h3><p>Deletes rows from database.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table name where to delete data. It will automatically be prefixed.</li><li><strong>$where</strong> (<em>string</em>) :  An optional SQL filter. You can use sql_logic() to prepare your conditions.</li></ul><p>Returns </p>boolean TRUE if the data has been delete from the table. FALSE otherwise.<h3>sql_truncate_table($table)</h3><p>Truncates a table.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table to truncate. It will automatically be prefixed.</li></ul><p>Returns </p>boolean TRUE if the table has been truncated. FALSE otherwise.<h3>sql_delete_table($table)</h3><p>Deletes a table.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table to delete. It will automatically be prefixed.</li></ul><p>Returns </p>boolean TRUE if the table has been deleted. FALSE otherwise.<h3>sql_delete_tables($foreignKeyCheck, $table)</h3><p>Deletes multiple tables.
</p><ul><li><strong>$foreignKeyCheck</strong> (<em>boolean</em>) :  By default, and if set to FALSE, foreign key checks will be ignored.</li><li><strong>$table</strong> (<em>array</em>) :  The tables to delete. They will automatically be prefixed. By default, and if set to NULL, all tables are deleted.</li></ul><p>Returns </p>boolean TRUE if the tables have been deleted. FALSE otherwise.<h3>sql_list_tables()</h3><p>Lists all tables from the current database.
</p><p>Returns </p>array An array of tables that exist in database.<h3>sql_quote($value, $column_or_table)</h3><p>Converts a value to its SQL representation.
</p><ul><li><strong>$value</strong> (<em>mixed</em>) :  The value to convert.</li><li><strong>$column_or_table</strong> (<em>boolean</em>) :  If set to TRUE, sanitize the string to accept a column or table name.</li></ul><p>Returns </p>mixed Returns the SQL representation of a value. If the value is NULL, returns 'NULL'. Otherwhise, PDO::quote is used.<h3>sql_describe($table)</h3><p>Describes a table.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table to describe.</li></ul><p>Returns </p>array Returns the table description (Column name, column type, Nullable, Key type, Default value, Extra)<h3>sql_table_exists($table)</h3><p>Checks if the table exists in the database.
</p><ul><li><strong>$table</strong> (<em>string</em>) :  The table to check for existence.</li></ul><p>Returns </p>boolean Returns TRUE if the table exists. FALSE otherwise.<h3>sql_create_table($options)</h3><p>Creates a table in database
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The table configuration
<ul>
<li>name string The table to create. It will automatically be prefixed.</li>
<li>hasID boolean If set to TRUE, an 'id' primary column with auto-increment behaviour will be inserted at the beginning of the table. TRUE by default.</li>
<li>columns array The columns to add to the table. Example : <pre><code>array('username VARCHAR(255) NOT NULL UNIQUE');</code></pre></li>
<li>primaryKeys array An array of column names to use for primary keys.</li>
<li>foreignKeys array An array of foreign keys. Example :
<pre><code>array(
'user_id' => 'user(id)',
'news_id' => array('name' => 'FK_news_ref', 'ref' => 'news(id)')
);</pre></code></li>
<li>collation string The collation to use. 'utf8_general_ci' by default.</li>
<li>engine string The engine to use. 'InnoDB' is used by default or when foreign keys have been set.</li>
</ul></li></ul><p>Returns </p>boolean Returns TRUE if the table has been created. FALSE otherwise.<h3>sql_driver()</h3><p>Returns the current PDO driver.
</p><p>Returns </p>boolean Returns TRUE if the table has been created. FALSE otherwise.