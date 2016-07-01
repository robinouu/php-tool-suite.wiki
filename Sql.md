<h2>sql.inc.php</h2>SQL Operations

This package handles SQL operations on MySQL databases.<hr /><h3>sql_connect</h3>Connects to an SQL database using PDO, or returns the current PDO object if already connected
```php
sql_connect(array('db' => 'cms'));
```
&nbsp;<p><strong>Parameters :</strong></p><ul><li>array $options The connection options
<ul>
<li>host string The host. '127.0.0.1' by default.</li>
<li>db string The SQL database to connect to.</li>
<li>user string The SQL username. 'root' by default.</li>
<li>pass string The user password. Empty by default.</li>
<li>charset string The connection charset to use. 'utf8' by default.</li>
</ul></li></ul><p><strong>Returned value : </strong>mixed The PDO object used for the connection or FALSE if the connection could not be established.<br /></p><hr /><h3>sql_disconnect</h3>Disconnects from the SQL connection started with sql_connect()<p><strong>Returned value : </strong>boolean TRUE if the connection has been unset. FALSE otherwise.<br /></p><hr /><h3>sql_prefix</h3>Returns the current table prefix.<p><strong>Returned value : </strong>string The current table prefix.<br /></p><hr /><h3>sql_create_db</h3>Creates a database and use it<p><strong>Parameters :</strong></p><ul><li>array $dbOptions
<ul>
<li>name string The database name</li>
<li>collation string The default collation for the database (utf8_bin by default)</li>
</ul></li></ul><p><strong>Returned value : </strong>bool TRUE if the database has been created. FALSE otherwise.<br /></p><hr /><h3>sql_query</h3>Queries the database.

```php
sql_query('SELECT COUNT(id) FROM users WHERE username = ?', array('Georges'));
```

The prepared values are automatically quoted correctly.<p><strong>Parameters :</strong></p><ul><li>string $query The query string to execute on the current database.</li><li>array $values The values to prepare. See</li><li>int $fetchMode The PDO fetch mode. Default to PDO::FETCH_ASSOC.</li></ul><p><strong>Returned value : </strong>mixed The actual result of the query, or a boolean result if $fetchMode is NULL.<br /></p><hr /><h3>sql_last_id</h3>Returns the last auto-incremented field inserted in database.<p><strong>Returned value : </strong>int The last auto-incremented field inserted in database.<br /></p><hr /><h3>sql_insert</h3>Inserts a row in database.<p><strong>Parameters :</strong></p><ul><li>string $table The table name where to insert data. It will automatically be prefixed.</li><li>array $fields An associative array containing the data to insert
```php
array('column1' => 'value1', 'column2' => 'value2');
```
&nbsp;</li></ul><p><strong>Returned value : </strong>boolean TRUE if the data has been inserted in the table. FALSE otherwise.<br /></p><hr /><h3>sql_update</h3>Updates rows in database.<p><strong>Parameters :</strong></p><ul><li>string $table The table name where to insert data. It will automatically be prefixed.</li><li>array $fields An associative array containing the columns to update
```php
array('column1' => 'value1', 'column2' => 'value2');
```
&nbsp;
</li><li>string $where An optional SQL filter. You can use sql_logic() to prepare your conditions.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the data has been updated in the table. FALSE otherwise.<br /></p><hr /><h3>sql_delete</h3>Deletes rows from database.<p><strong>Parameters :</strong></p><ul><li>string $table The table name where to delete data. It will automatically be prefixed.</li><li>string $where An optional SQL filter. You can use sql_logic() to prepare your conditions.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the data has been delete from the table. FALSE otherwise.<br /></p><hr /><h3>sql_truncate</h3>Truncates a table.<p><strong>Parameters :</strong></p><ul><li>string $table The table to truncate. It will automatically be prefixed.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the table has been truncated. FALSE otherwise.<br /></p><hr /><h3>sql_delete_table</h3>Deletes a table.<p><strong>Parameters :</strong></p><ul><li>string $table The table to delete. It will automatically be prefixed.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the table has been deleted. FALSE otherwise.<br /></p><hr /><h3>sql_delete_tables</h3>Deletes multiple tables.<p><strong>Parameters :</strong></p><ul><li>boolean $foreignKeyCheck By default, and if set to FALSE, foreign key checks will be ignored.</li><li>array $table The tables to delete. They will automatically be prefixed. By default, and if set to NULL, all tables are deleted.</li></ul><p><strong>Returned value : </strong>boolean TRUE if the tables have been deleted. FALSE otherwise.<br /></p><hr /><h3>sql_list_tables</h3>Lists all tables from the current database.<p><strong>Returned value : </strong>array An array of tables that exist in database.<br /></p><hr /><h3>sql_quote</h3>Converts a value to its SQL representation.<p><strong>Parameters :</strong></p><ul><li>mixed $value The value to convert.</li><li>boolean $column_or_table If set to TRUE, sanitize the string to accept a column or table name.</li></ul><p><strong>Returned value : </strong>mixed Returns the SQL representation of a value. If the value is NULL, returns 'NULL'. Otherwhise, PDO::quote is used.<br /></p><hr /><h3>sql_describe</h3>Describes a table.<p><strong>Parameters :</strong></p><ul><li>string $table The table to describe.</li></ul><p><strong>Returned value : </strong>array Returns the table description (Column name, column type, Nullable, Key type, Default value, Extra)<br /></p><hr /><h3>sql_table_exists</h3>Checks if the table exists in the database.<p><strong>Parameters :</strong></p><ul><li>string $table The table to check for existence.</li></ul><p><strong>Returned value : </strong>boolean Returns TRUE if the table exists. FALSE otherwise.<br /></p><hr /><h3>sql_create_table</h3>Creates a table in database<p><strong>Parameters :</strong></p><ul><li>array $options The table configuration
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
<li>collation string The collation to use. 'utf8_bin' by default.</li>
<li>engine string The engine to use. 'InnoDB' is used by default or when foreign keys have been set.</li>
</ul></li></ul><p><strong>Returned value : </strong>boolean Returns TRUE if the table has been created. FALSE otherwise.<br /></p><hr /><h3>sql_driver</h3>Returns the current PDO driver.<p><strong>Returned value : </strong>boolean Returns TRUE if the table has been created. FALSE otherwise.<br /></p><hr /><h3>sql_import_csv</h3>Imports a CSV file into database

```php
sql_import_csv(array('table' => 'datas', 'filename' => '/home/user/public_html/datas/datas.csv'));
```

&nbsp;<p><strong>Parameters :</strong></p><ul><li>array $options
<ul>
<li>charset : 'utf8' by default</li>
<li>columns : an array of columns to register, or null if you want all of them</li>
<li>lineStarting : a delimiter for line starting</li>
<li>lineEnding : a delimiter for line ending</li>
<li>fieldEnclosing : a delimiter for field enclosing</li>
<li>fieldEscaping : a delimiter for field escaping</li>
<li>fieldEnding : a delimiter for field ending</li>
<li>ignoreLines : number of lines to ignore</li>
</ul></li></ul><p><strong>Returned value : </strong>type<br /></p><hr /><h3>sql_is_compare_operator</h3>Checks if a string is an sql compare operator