# Hooks

## Quick start

The `Hooks` class exposes all methods of the actions and filters system.

Start by including the class file and instantiate the hooks manager:

```php
include_once('Hooks.class.php');
$hooks = new Hooks();
```

In the main app, apply actions and filters:

```php
$hooks->do_action('header_action');

$new_name = $hooks->apply_filters('render_name', $name);
```

In the plugins, declare actions and filters:

```php
$hooks->add_action('header_action', 'echo_this_in_header');
function echo_this_in_header() {
   echo 'this came from a hooked function';
}

$hooks->add_filter('render_name', 'append_this_to_name');
function append_this_to_name($name) {
   return 'Hello ' . $name;
}
```

***

**Continue Reading :**

* [Actions hooks](https://github.com/mistic100/PHP-Hooks/wiki/Actions-hooks)
* [Filters hooks](https://github.com/mistic100/PHP-Hooks/wiki/Filters-hooks)