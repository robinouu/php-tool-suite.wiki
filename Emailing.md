<h2>mail.inc.php</h2><p>In this package, you will find methods to handle emails.<br />
<br />
To send an HTML email :<br />
<br />
```php<br />
$content = '<p><strong>Hello World !</strong></p>';<br />
email(array('to' => array('email1@tld.com', 'email2@tld.com'), 'from' => 'sender@tld.com', 'content' => $content));<br />
```<br />
<br />
Attached files :<br />
<br />
```php<br />
$content = '<p><strong>Hello World !</strong></p>';<br />
$files = array(array('filename' => 'DownloadedData.csv', data' => file_get_contents(dirname(__FILE__).'/data.csv')));<br />
email(array('to' => 'email1@tld.com', 'from' => 'sender@tld.com', 'content' => $content, 'attachments' => $files));<br />
```<br />
<br />
You can also send raw mails (pure text) with setting the html variable to false in the options array.</p><hr /><h3>email</h3><p><i>Sends an email to one or multiple targets</i></p><p><strong>Parameters :</strong></p><ul><li>array $options
<ul>
<li>to : string|array An email list to receive the mail</li>
<li>from : string|array An email list from which the mail was sent</li>
<li>subjet : string The email subject</li>
<li>charset : string The email charset (utf-8 by default)</li>
<li>content : string The message to send</li>
<li>attachments : array The file attachments</li>
<li>html : bool Is the content an HTML template ? TRUE by default.</li>
</ul></li></ul><p><strong>Returned value : </strong>type<br /></p>