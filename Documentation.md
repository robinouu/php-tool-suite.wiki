<h2>doc.inc.php</h2><p>This package can manage the process of generating a PHP documentation from phpDoc syntax convention.

So, you can create a minimal documentation from this code :
<pre><code>$doc = doc_from_dir("src");
foreach( $doc as $element ){
if( isset($element['summary']) ){
print $element['summary'] . br();
}
}</code></pre>

It parses the code into array('param' => 'value') arrays of tokens ($doc).
After that, you browse the documentation tokens and display their summary.

There are plenty of tags (@package, @subpackage, @param, @return, @see that can be parsed, basically everything with a @ in front of it)</p><hr /><h3>doc_from_dir</h3><p><i>Returns the tokens generated from a directory</i></p><p><strong>Parameters :</strong></p><ul><li>$dirpath string The path to explore.s</li><li>$exclude string An optional array of paths to ignore.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p><hr /><h3>doc_from_file</h3><p><i>Returns the tokens generated from a file</i></p><p><strong>Parameters :</strong></p><ul><li>$filepath string The filepath.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p>