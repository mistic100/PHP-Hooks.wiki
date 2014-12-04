# Hooks

## Quick start

The `Hooks` class exposes all methods of the actions and filters system.

Actions are used to identify specific locations of the app (eg: `begin_page`, `before_render`) and filters are used to modify app variables (eg: `render_name`, `can_register`).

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

## Parameters

For both actions and filters you can provide additional parameters that will be transmitted to each callback.

The only required parameter is the value on which filters are applied, which MUST be returned by each filter callback.


***

**Continue Reading :**

* [Actions hooks](https://github.com/mistic100/PHP-Hooks/wiki/Actions-hooks)
* [Filters hooks](https://github.com/mistic100/PHP-Hooks/wiki/Filters-hooks)