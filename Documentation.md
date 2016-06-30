<h2>doc.inc.php</h2><p>This package can manage the process of generating a PHP documentation from phpDoc syntax convention.<br />
<br />
So, you can create a minimal documentation from this code :<br />
```php<br />
$doc = doc_from_dir("src");<br />
foreach( $doc as $element ){<br />
if( isset($element['summary']) ){<br />
print $element['summary'] . br();<br />
}<br />
}<br />
```<br />
<br />
It parses the code into array('param' => 'value') arrays of tokens ($doc).<br />
After that, you browse the documentation tokens and display their summary.<br />
<br />
There are plenty of tags (@package, @subpackage, @param, @return, @see that can be parsed, basically everything with a @ in front of it)</p><hr /><h3>doc_from_dir</h3><p><i>Returns the tokens generated from a directory</i></p><p><strong>Parameters :</strong></p><ul><li>$dirpath string The path to explore.s</li><li>$exclude string An optional array of paths to ignore.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p><hr /><h3>doc_from_file</h3><p><i>Returns the tokens generated from a file</i></p><p><strong>Parameters :</strong></p><ul><li>$filepath string The filepath.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p>