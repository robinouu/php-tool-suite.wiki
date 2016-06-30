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

As you can see, fields must be at least named individually (except when using models)</p><hr /><h3>Field</h3><hr /><h3>getFieldName</h3><p><i>Field abstract class</i></p><hr /><h3>TextField</h3><hr /><h3>getFieldName</h3><p><i>Gets the field caption</i></p><p><strong>Returned value : </strong>string the field name (or label if not empty)<br /></p><hr /><h3>TextField</h3><hr /><h3>validate</h3><p><i>Validates a value using field specifications</i></p><p><strong>Parameters :</strong></p><ul><li>$value The value to test for</li></ul><p><strong>Returned value : </strong>boolean TRUE if the field have been validated, FALSE otherwise.<br /></p><hr /><h3>TextField</h3><hr /><h3>getHTMLAttributes</h3><p><i>Returns an array of HTML attributes used by the field</i></p><p><strong>Returned value : </strong>array An array of HTML attributes<br /></p><hr /><h3>TextField</h3><hr /><h3>getHTMLTag</h3><p><i>Returns an HTML representation of the field</i></p><p><strong>Returned value : </strong>string The HTML tag<br /></p><hr /><h3>TextField</h3><hr /><h3>getSQLField</h3><p><i>Returns an SQL representation of the field</i></p><p><strong>Returned value : </strong>array The SQL field properties<br /></p><hr /><h3>TextField</h3><hr /><h3>__construct</h3><p><i>Class TextField extends Field

A <textarea> field :
```php
$message = new TextField(array('name' => 'message', 'maxlength' => -1));
```

Attributes :
value, id, name, readonly, required, placeholder, disabled, hidden, class</i></p><hr /><h3>NumberField</h3><hr /><h3>__construct</h3><p><i>class NumberField extends TextField

The number field is specific for integer and floating values.

```php
$quantity = new NumberField(array('name' => 'quantity', 'min' => '5', 'max' => 99));
```

Attributes :
min, max, step</i></p><hr /><h3>BooleanField</h3><hr /><h3>__construct</h3><p><i>class BooleanField extends Field

A checkbox equivalent. Checks if its TRUE or FALSE.

```php
$has_newsletter = new BooleanField(array('name' => 'newsletter'));
```

Attributes :
checked, value, id, name, readonly, required, placeholder, disabled, hidden, checcked</i></p><hr /><h3>PasswordField</h3><hr /><h3>__construct</h3><p><i>class PasswordField extends TextField

A password field.

```php
$password = new PasswordField(array('name' => 'password', 'required' => true, 'minlength' => 6));
```

Validatation is inherited from textfield validator.</i></p><hr /><h3>EmailField</h3><hr /><h3>__construct</h3><p><i>class EmailField extends TextField

A textfield specific to email validation.

```php
$email = new EmailField(array('name' => 'email'));
```

Emails are validated according to RFCs 5321, 5322 and others.</i></p><hr /><h3>PhoneField</h3><hr /><h3>__construct</h3><p><i>class PhoneField extends TextField

A phone field.

```php
$mobile = new PhoneField(array('name' => 'mobile'));
```

It handles international validation</i></p><hr /><h3>DateField</h3><hr /><h3>__construct</h3><p><i>class DateField extends TextField

A date field (handles international validation).

```php
$mobile = new PhoneField(array('name' => 'mobile'));
```

Attributes :
format, min, max</i></p><hr /><h3>RelationField</h3><hr /><h3>getSQLField</h3><p><i>class RelationField extends NumberField

A field specific to model relations

```php
$fighter = new RelationField(array('name' => 'fighter', 'data' => 'player'));
```

Relations are represented by INT(11) in sql databases.</i></p><hr /><h3>DateTimeField</h3><hr /><h3>__construct</h3><p><i>class DateTimeField extends DateField

A date/time field (Y-m-d H:i:s by default)

```php
$created_at = new DateTimeField(array('name' => 'created_at'));
```

Attributes :
format</i></p><hr /><h3>TimeField</h3><hr /><h3>__construct</h3><p><i>class TimeField extends DateField


A time field (H:i:s by defult)

```php
$hour = new TimeField(array('name' => 'hour'));
```

Attributes :
format</i></p><hr /><h3>SelectField</h3><hr /><h3>__construct</h3><p><i>class SelectField extends DateField

A field that contains a <select /> list of selection.

```php
$lang = new SelectField(array('name' => 'lang', 'datas' => array('en', 'fr')));
```

Attributes :
datas : An associative array of key/value pairs or a simple array.</i></p>