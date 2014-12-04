## Quick start

The `Shortcodes` class exposes all methodes of the shortcodes system.

Start by including the class file and instantiate the shortcodes manager:

```php
include_once('Shortcodes.class.php');
$code = new Shortcodes();
```

Optionally you can provide an instance of `Hooks` to enable various actions and filters (TODO: doc page).

```php
$code = new Shortcodes($hooks);
```

In the main app parse content where shortcodes are allowed.

```php
echo $codes->do_shortcodes($content);
```

In the plugins, declare shortcodes:

```php
$codes->add_shortcode('b', 'BBCode_bold');

function BBCode_bold($params, $content) {
  return '<b>' . $content . '</b>';
}
```