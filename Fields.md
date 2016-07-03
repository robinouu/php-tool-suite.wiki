<h1>Fields</h1>Fields are the way to communicate your validated data to data models.

They are very useful for immediate data validation like this email checker :
```php
$emailField = new EmailField(array('name' => 'emailField'));
$value = 'user@tld.com';
if ($emailField->validate($value)){
print 'valid email';
}else{
print 'invalid email';
}
```

As you can see, fields must be at least named individually (except when using models)<hr /><h2>Field</h2>Field abstract class<hr /><h2>getFieldName</h2>Gets the field caption<p><strong>Returned value : </strong>string the field name (or label if not empty)<br /></p><hr /><h2>validate</h2>Validates a value using field specifications<p><strong>Parameters :</strong></p><ul><li>$value The value to test for</li></ul><p><strong>Returned value : </strong>boolean TRUE if the field have been validated, FALSE otherwise.<br /></p><hr /><h2>getHTMLAttributes</h2>Returns an array of HTML attributes used by the field<p><strong>Returned value : </strong>array An array of HTML attributes<br /></p><hr /><h2>getHTMLTag</h2>Returns an HTML representation of the field<p><strong>Returned value : </strong>string The HTML tag<br /></p><hr /><h2>getSQLField</h2>Returns an SQL representation of the field<p><strong>Returned value : </strong>array The SQL field properties<br /></p><hr /><h2>TextField</h2>Class TextField extends Field

A textarea field :
```php
$message = new TextField(array('name' => 'message', 'maxlength' => -1));
```

Attributes :
value, id, name, readonly, required, placeholder, disabled, hidden, class<hr /><h2>TextAreaField</h2>TextAreaField<hr /><h2>NumberField</h2>class NumberField extends TextField

The number field is specific for integer and floating values.

```php
$quantity = new NumberField(array('name' => 'quantity', 'min' => '5', 'max' => 99));
```

Attributes :
min, max, step<hr /><h2>BooleanField</h2>class BooleanField extends Field

A checkbox equivalent. Checks if its TRUE or FALSE.

```php
$has_newsletter = new BooleanField(array('name' => 'newsletter'));
```

Attributes :
checked, value, id, name, readonly, required, placeholder, disabled, hidden, checcked<hr /><h2>PasswordField</h2>class PasswordField extends TextField

A password field.

```php
$password = new PasswordField(array('name' => 'password', 'required' => true, 'minlength' => 6));
```

Validatation is inherited from textfield validator.<hr /><h2>EmailField</h2>class EmailField extends TextField

A textfield specific to email validation.

```php
$email = new EmailField(array('name' => 'email'));
```

Emails are validated according to RFCs 5321, 5322 and others.<hr /><h2>PhoneField</h2>class PhoneField extends TextField

A phone field.

```php
$mobile = new PhoneField(array('name' => 'mobile'));
```

It handles international validation<hr /><h2>DateField</h2>class DateField extends TextField

A date field (handles international validation).

```php
$mobile = new PhoneField(array('name' => 'mobile'));
```

Attributes :
format, min, max<hr /><h2>RelationField</h2>class RelationField extends NumberField

A field specific to model relations

```php
$fighter = new RelationField(array('name' => 'fighter', 'data' => 'player'));
```

Relations are represented by INT(11) in sql databases.<hr /><h2>DateTimeField</h2>class DateTimeField extends DateField

A date/time field (Y-m-d H:i:s by default)

```php
$created_at = new DateTimeField(array('name' => 'created_at'));
```

Attributes :
format<hr /><h2>TimeField</h2>class TimeField extends DateField


A time field (H:i:s by defult)

```php
$hour = new TimeField(array('name' => 'hour'));
```

Attributes :
formatclass SelectField extends DateField

A field that contains a list of selection.

```php
$lang = new SelectField(array('name' => 'lang', 'datas' => array('en', 'fr')));
```

Attributes :
datas : An associative array of key/value pairs or a simple array.