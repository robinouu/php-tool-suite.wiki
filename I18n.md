<h3>set_locale($locale)</h3><p>Sets the current locale
</p><ul><li><strong>$locale</strong> (<em>string|array</em>) :  The locale to set, or an array of locales ordered by priority. By default, it is set to 'en_US'</li></ul><p>Returns </p>boolean TRUE if a locale have been set, FALSE otherwise.<h3>current_locale()</h3><p>Returns the current locale, that has been set by set_locale()
</p><p>Returns </p>string The current locale or an empty string.<h3>preferred_locale()</h3><p>Returns the user preferred locale (uses detect_languages() internally)
</p><p>Returns </p>string The user preferred locale or an empty string.<h3>current_lang()</h3><p>Returns the current lang
</p><p>Returns </p>string The current lang or an empty string<h3>preferred_lang()</h3><p>Returns the user preferred lang (uses detect_languages() internally)
</p><p>Returns </p>string The user preferred lang or an empty string<h3>detect_languages()</h3><p>Detects user preferred languages, based on HTTP_ACCEPT_LANGUAGE request variable
</p><p>Returns </p>array An array of detected languages, sorted by priority (q).<h3>load_translations($options)</h3><p>Loads translation in memory
</p><ul><li><strong>$options</strong> (<em>array</em>) :  The translation options
<ul>
<li>method string Can be 'gettext', or 'array'.</li>
<li>dir string Used by gettext method, the directory containing the .po/.mo files</li>
<li>file string Used by gettext method, the translation filename to load (without the extension)</li>
<li>codeset string Used by gettext method, 'UTF-8' by default. Change it if you have set a custom locale codeset</li>
<li>translations array Used by array method, an array of translations (the key contains the context, the value contains the translation).</li>
</ul></li></ul><h3>t($context, $args)</h3><p>Translates a string using current translation method
</p><ul><li><strong>$context</strong> (<em>string</em>) :  The string to translate</li><li><strong>$args</strong> (<em>array</em>) :  The argument to use for that string. This method works in fact like vsprintf() for translated strings.</li></ul><p>Returns </p>string The translated string or the context string if not found.<h3>__()</h3><p>An alias of t() for compatibility purpose
</p>