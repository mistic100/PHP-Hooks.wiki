Go back: [Hooks](https://github.com/mistic100/PHP-Hooks/wiki/Hooks)

## Methods

### add_filter
Hooks a function or method to a specific filter action.

* **tag** (string). The name of the filter to hook the **$function_to_add** to.
* **function_to_add** (Callable). The name of the function to be called when the filter is applied.
* **priority** (int, optional). Used to specify the order in which the functions associated with a particular action are executed (default: 50). Lower numbers correspond with earlier execution, and functions with the same priority are executed in the order in which they were added to the action.
* **include_path** (string, optional). File to include before executing the callback.

```php
// declare a filter on "filter_name" by calling the static method "my_method" in the class "MyClass"
// the class file is loaded on demand by PHP Hooks
$hooks->add_filter('filter_name', array('MyClass', 'my_method'),
  Hooks::PRIORITY_NEUTRAL, 'include/MyClass.class.php');
```

### apply_filters
Call the functions added to a filter hook.

* **tag** (string). The name of the filter hook.
* **value** (mixed). The value on which the filters hooked to are applied on.
* **arg,...** (mixed, optional). Additional variables passed to the functions hooked to **$tag**.
* _Will return the filtered value after all hooked functions are applied to it._

```php
// Execute all filters attached to "filter_name", with some parameters
$new _var = $hooks->apply_filters('filter_name', $var, 'foo', 4, false);
```

### apply_filters_ref_array
Same as **apply_filters** but take an array of parameters (main value + additional arguments).

```php
// Execute all filters attached to "filter_name", with some parameters
$params = array($var, 'foo', 4, false);
$new _var = $hooks->apply_filters_ref_array('filter_name', $params);
```

### remove_filter
Removes a function from a specified filter hook.

* **tag** (string). The filter hook to which the function to be removed is hooked.
* **function_to_remove** (Callable). The name of the function which should be removed.
* **priority** (int, optional). The priority of the function (default: 50).
* _Will return a boolean whether the function was removed._

```php
// remove the callback previously attached to "filter_name"
$hooks->remove_filter('filter_name', array('MyClass', 'my_method'), Hooks::PRIORITY_NEUTRAL);
```

### remove_all_filters
Removes all functions attached to a filter hook, optionally for a particular priority.

* **tag** (string). The filter hook to which the functions to be removed are hooked.
* **priority** (int, optional).

```php
// remove all callbacks attached to "filter_name"
$hooks->remove_all_filters('filter_name');

// remove all callbacks of priority 50 attached to "filter_name"
$hooks->remove_all_filters('filter_name', Hooks::PRIORITY_NEUTRAL);
```

### has_filter
Check if any filter has been registered for a hook.

* **tag** (string). The name of the filter hook.
* **function_to_check** (Callable, optional). If omitted, returns boolean for whether the hook has anything registered. When checking a specific function, the priority of that hook is  returned, or false if the function is not attached.
* _Will return a boolean of the hook priority._ When using the **$function_to_check** argument, this function may return a non-boolean value that evaluates to false (e.g.) 0, so use the === operator for testing the return value.

```php
// check if any callback is attached to "filter_name"
$hooks->has_filter('filter_name');

// check if the callback "my_callback" is attached to "filter_name" and returns it's priority if found
$hooks->has_filter('filter_name', 'my_callback');
```

### doing_filter
Check is a filter is currently being processed.

* **tag** (string, optional). The name of the filter hook. If ommited, will return true whether any filter is running.
* _Will return a boolean._

```php
// returns if "filter_name" is currently in the filter chain
$hooks->doing_filter('filter_name');
```

### disable_filter / enable_filter
Disable and enable a filter or a specific filter callback without removing it.

* **tag** (string). The name of the filter hook.
* **function** (Callable, optional). Specific callback to disable/enable.
* **priority** (int, optional). Priority of the callback to disable/enable.
* _Will return true if the action has been successfully disabled/enabled._

```php
// disable all filter on "filter_name"
$hooks->disable_filter('filter_name');

// enable a specific handler on "filter_name"
$hooks->enable_filter('filter_name', 'my_method');
```