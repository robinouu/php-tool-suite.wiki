<h3>dom($html)</h3><p>Parse an HTML string into DOM.
It's just a wrapper around the <a href="http://simplehtmldom.sourceforge.net/" target="_blank">simplehtmldom</a> string parser.
</p><ul><li><strong>$html</strong> (<em>string</em>) :  The HTML string to parse.</li></ul><p>Returns </p>a DOM representation of the HTML data<h3>stylesheet($attrs)</h3><p>Returns an HTML stylesheet link tag
</p><ul><li><strong>$attrs</strong> (<em>array</em>) :  The link tag attributes ('src', 'media'...)</li></ul><p>Returns </p>an HTML stylesheet link
<link rel="stylesheet" type="text/css" src="jquery.min.css" /><h3>javascript($attrs)</h3><p>Returns an HTML external javascript tag
</p><ul><li><strong>$attrs</strong> (<em>array</em>) :  The script tag attributes ('src', 'defer', 'async'...)</li></ul><p>Returns </p>an HTML external javascript tag
<script type="text/javascript" src="jquery.min.js"></script><h3>html5($options)</h3><p>Returns a minimal template of an HTML 5 valid page
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The page options
<ul>
<li>title string The page title</li>
<li>meta array An array of meta key/value pairs</li>
<li>lang string The page lang. Default to current_lang()</li>
<li>stylesheets string Appends stylesheets tags to the head</li>
<li>scripts string Appends scripts tags to the end of the body</li>
<li>body string The page content</li>
</ul></li></ul><p>Returns </p>string The HTML 5 template.<h3>menu($items, $attrs, $callback, $isNav)</h3><p>Returns an HTML representation of a menu.
</p><ul><li><strong>$items</strong> (<em>array</em>) :  The menu items. If the array is associative, creates hyperlinks for values.</li><li><strong>$attrs</strong> (<em>array</em>) :  The ul attributes.</li><li><strong>$callback</strong> (<em>callable</em>) :  An optional callback to use to print the items content.</li><li><strong>$isNav</strong> (<em>boolean</em>) :  If set to TRUE, wraps the menu with a navigation ARIA role on a nav tag.</li></ul><p>Returns </p>An HTML representation of a menu<h3>br()</h3><p></p><p>Returns </p>'<br />'<h3>hr()</h3><p></p><p>Returns </p>'<hr />'<h3>tag($tag, $content, $attrs, $inline)</h3><p>Returns an HTML tag
</p><ul><li><strong>$tag</strong> (<em>string</em>) :  The tag name.</li><li><strong>$content</strong> (<em>string</em>) :  The tag content.</li><li><strong>$attrs</strong> (<em>array</em>) :  The tag attributes</li><li><strong>$inline</strong> (<em>boolean</em>) :  If TRUE if specified, the HTML inline format will be used. (for tags like link,br,hr...)</li></ul><p>Returns </p>a properly formatted HTML tag<h3>title($content, $level, $attrs)</h3><p>Returns an HTML title (hn)
</p><ul><li><strong>$content</strong> (<em>string</em>) :  The content of the hn</li><li><strong>$level</strong> (<em>int</em>) :  The hn hierarchy level (1-6)</li><li><strong>$attrs</strong> (<em>array</em>) :  The hn attributes</li></ul><p>Returns </p>The hn title tag<h3>text($content)</h3><p>Encodes a text to its HTML representation
</p><ul><li><strong>$content</strong> (<em>string</em>) :  The text content</li></ul><p>Returns </p>The HTML representation of a text.<h3>p()</h3><p></p><p>Returns </p>a <p> paragraph<h3>attrs($attrs)</h3><p>Returns an HTML tag attributes.
</p><ul><li><strong>$attrs</strong> (<em>array</em>) :  The attributes with their respective string values.</li></ul><p>Returns </p>string an HTML list of attributes, joined by spaces.<h3>table()</h3><p>Returns a valid W3C/WCAG table

</p>