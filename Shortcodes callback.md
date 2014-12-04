Go back: [Shortcodes](https://github.com/mistic100/PHP-Hooks/wiki/Shortcodes)

## Basics

A shortcode callback can take up to four parameters:

* **attrs** (array) List of attributes.
* **content** (string) Content of the tag.
* **tag** (string) The tag name.
* **attrs_parser** (Callable) A special function designed to merge provided attributes with potential default values.

And it must return a string by which the shortcode will be replaced.

The **$attrs** array will contain both attributes with and without value. Example:

```
[slider no-thumbnail width=150]
```

```php
// $attrs
array(
  0 => 'no-thumbnail',
  'width' => '150',
)
```

## Defaults values
In many cases you will have to design a shortcode with numerous optional attributes. The **$attrs_parser** parameter contains a function designed for this purpose.

It takes the list of supported attributes and their default values as first parameter and **$attrs** as second parameter, and returns an array where unknown attributes have been removed and missing attributes have been added with their default values.

```php
// initial $attrs 
array(
  0 => 'no-thumbnail',
  'width' => 150,
)

$defaults = array(
  'no-thumbnail',
  'no-title',
  'width' => 100,
  'height' => 100,
);

$attrs = $attrs_parser($default, $attrs);

// $attrs is now
array(
  'no-thumbnail' => true,
  'no-title' => false,
  'width' => 150,
  'height' => 100,
)
```

As you can see, attributes without value have been converted to booleans wether they were found or not.

### Automatic validation
The defaults array you give to the attributes parser can be a simple list of default values or contain a regular expression for value validation. If the validation does not pass, the default value will be used instead.

To use this feature, define each value as an array, the first entry is a [filter_var](http://php.net/manual/filter.filters.validate.php) flag or a regular expression and the second entry is the actual default value.

```php
$defaults = array(
  'width' => array(FILTER_VALIDATE_INT, 100),
  'title' => array(FILTER_VALIDATE_BOOLEAN, true),
  'mode' => array('/^(vertical|horizontal)$/i', 'horizontal'),
);
```
