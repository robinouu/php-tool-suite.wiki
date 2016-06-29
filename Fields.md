<h2>field.inc.php</h2><p>Fields are the way to communicate your validated data to data models.

They are very useful for immediate data validation like this email checker :
```php
$emailField = new EmailField(array('name' => 'emailField'));
if ($emailField->validate('user@tld.com')){
print  'valid email';
}else{
print 'invalid email'
}
```

As you can see, fields must be at least named individually (except when using models)</p><hr /><h3>getFieldName</h3><p><i>Field abstract class</i></p><hr /><h3>validate</h3><p><i>Validates a value using field specifications</i></p><p><strong>Parameters :</strong></p><ul><li>$value The value to test for</li></ul><p><strong>Returned value : </strong>boolean TRUE if the field have been validated, FALSE otherwise.<br /></p><hr /><h3>getHTMLAttributes</h3><p><i>Returns an array of HTML attributes used by the field</i></p><p><strong>Returned value : </strong>array An array of HTML attributes<br /></p><hr /><h3>getHTMLTag</h3><p><i>Returns an HTML representation of the field</i></p><p><strong>Returned value : </strong>string The HTML tag<br /></p><hr /><h3>getSQLField</h3><p><i>Returns an SQL representation of the field</i></p><p><strong>Returned value : </strong>array The SQL field properties<br /></p>