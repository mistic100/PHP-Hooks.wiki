Go back: [Shortcodes](https://github.com/mistic100/PHP-Hooks/wiki/Shortcodes)

## Methods

### add_shortcode
Hooks a function or method to a specific shortcode. If a function is already hooked to this shortcode, **it will be replaced**.

You can provide multiple tags which will be parsed with the same function.

* **tag** (string|string[]). Shortcode tag to be searched in content.
* **function** (Callable). Hook to run when shortcode is found.
* **include_path** (string, optional). File to include before executing the callback.

```php
// declare two shortcodes "b" and "bold" which will be parsed by the static method "bold" in the class "BBCode"
// the class file is loaded on demand by PHP Hooks
$codes->add_shortcode(array('b', 'bold'), array('BBCode', 'bold'), 'include/BBCode.class.php');
```

See [Shortcodes syntax](https://github.com/mistic100/PHP-Hooks/wiki/Shortcodes-syntax) and [Shortcodes callback](https://github.com/mistic100/PHP-Hooks/wiki/Shortcodes-callback) for details.

### do_shortcode
Parse a string by calling each callback for all found shortcodes.

* **content** (string) The string to parse.
* **tag** (string|string[], optional) Parse only some shortcodes. 
* _Will return the string after parsing all known shortcodes._

```php
// parse all shortcodes
$content = $codes->do_shortcode($content);

// parse only [b] and [i]
$content = $codes->do_shortcode($content, array('b', 'i'));
```

### remove_shortcode
Removes a specific shortcode.

* **tag** (string). The name of the shortcode to remove.

```php
// remove the shortcode "b"
$codes->remove_shortcode('b');
```

### remove_all_shortcodes
As it says.

```php
$codes->remove_all_shortcodes();
```

### shortcode_exists
Checks id a specific shortcode exists.

* **tag** (string). The name of the shortcode to remove.
* _Will return a boolean whether the shortcode has been registered._

```php
// check if the shortcode "b" exists
$codes->shortcode_exists('b');
```

### has_shortcode
Checks if a string involves a know shortcode.

* **content** (string). The string to check for shortcodes.
* **tag** (string, optional). The name of a shortcode to look for.
* _Will return a boolean whether any shortcode or **$tag** is found in **$content**._

```php
// check if $content uses any known shortcode
$codes->has_shortcode($content);

// check if $content uses the "b" shortcode
$codes->has_shortcode($content, 'b');
```