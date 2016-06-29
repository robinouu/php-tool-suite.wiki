<h2>doc.inc.php</h2><p>This&nbsp;package&nbsp;can&nbsp;manage&nbsp;the&nbsp;process&nbsp;of&nbsp;generating&nbsp;a&nbsp;PHP&nbsp;documentation&nbsp;from&nbsp;phpDoc&nbsp;syntax&nbsp;convention.

So,&nbsp;you&nbsp;can&nbsp;create&nbsp;a&nbsp;minimal&nbsp;documentation&nbsp;from&nbsp;this&nbsp;code&nbsp;:
<pre><code>$doc&nbsp;=&nbsp;doc_from_dir("src");
foreach(&nbsp;$doc&nbsp;as&nbsp;$element&nbsp;){
if(&nbsp;isset($element['summary'])&nbsp;){
print&nbsp;$element['summary']&nbsp;.&nbsp;br();
}
}</code></pre>

It&nbsp;parses&nbsp;the&nbsp;code&nbsp;into&nbsp;array('param'&nbsp;=>&nbsp;'value')&nbsp;arrays&nbsp;of&nbsp;tokens&nbsp;($doc).
After&nbsp;that,&nbsp;you&nbsp;browse&nbsp;the&nbsp;documentation&nbsp;tokens&nbsp;and&nbsp;display&nbsp;their&nbsp;summary.

There&nbsp;are&nbsp;plenty&nbsp;of&nbsp;tags&nbsp;(@package,&nbsp;@subpackage,&nbsp;@param,&nbsp;@return,&nbsp;@see&nbsp;that&nbsp;can&nbsp;be&nbsp;parsed,&nbsp;basically&nbsp;everything&nbsp;with&nbsp;a&nbsp;@&nbsp;in&nbsp;front&nbsp;of&nbsp;it)</p><hr /><h3>doc_from_dir</h3><p><i>Returns&nbsp;the&nbsp;tokens&nbsp;generated&nbsp;from&nbsp;a&nbsp;directory</i></p><p><strong>Parameters :</strong></p><ul><li>$dirpath string The path to explore.s</li><li>$exclude string An optional array of paths to ignore.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p><hr /><h3>doc_from_file</h3><p><i>Returns&nbsp;the&nbsp;tokens&nbsp;generated&nbsp;from&nbsp;a&nbsp;file</i></p><p><strong>Parameters :</strong></p><ul><li>$filepath string The filepath.</li></ul><p><strong>Returned value : </strong>array The documentation tokens.<br /></p>