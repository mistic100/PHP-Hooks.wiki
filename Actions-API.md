Go back: [Hooks](https://github.com/mistic100/PHP-Hooks/wiki/Hooks)

## Methods

### add_action
Hooks a function on to a specific action.

* **tag** (string). The name of the action to which the **$function_to_add** is hooked.
* **function_to_add** (Callable). The name of the function you wish to be called.
* **priority** (int, optional). Used to specify the order in which the functions associated with a particular action are executed (default: 50). Lower numbers correspond with earlier execution, and functions with the same priority are executed in the order in which they were added to the action.
* **include_path** (string, optional). File to include before executing the callback.

```php
// declare an action on "action_name" by calling the static method "my_method" in the class "MyClass"
// the class file is loaded on demand by PHP Hooks
$hooks->add_action('action_name', array('MyClass', 'my_method'),
  Hooks::PRIORITY_NEUTRAL, 'include/MyClass.class.php');
```

### do_action
Execute functions hooked on a specific action hook.

* **tag** (string). The name of the action hook.
* **arg,...** (mixed, optional). Additional arguments which are passed to the functions hooked to the action.
* _Will return null if **$tag** does not exist_.

```php
// Execute all callbacks attached to "action_name", with some parameters
$hooks->do_action('action_name', 'foo', 4, false);
```

### do_action_ref_array
Same as **do_action** but takes an array of additional arguments.

```php
// Execute all callbacks attached to "action_name", with some parameters
$params = array('foo', 4, false);
$hooks->do_action_ref_array('action_name', $params);
```

### remove_action
Removes a function from a specified action hook.

* **tag** (string). The action hook to which the function to be removed is hooked.
* **function_to_remove** (Callable). The name of the function which should be removed.
* **priority** (int, optional). The priority of the function (default: 50).
* _Will return a boolean whether the function was removed_.

```php
// remove the callback previously attached to "action_name"
$hooks->remove_action('action_name', array('MyClass', 'my_method'), Hooks::PRIORITY_NEUTRAL);
```

### remove_all_actions
Removes all functions attached to an action hook, optionally for a particular priority.

* **tag** (string). The action hook to which the functions to be removed are hooked.
* **priority** (int, optional).

```php
// remove all callbacks attached to "action_name"
$hooks->remove_all_actions('action_name');

// remove all callbacks of priority 50 attached to "action_name"
$hooks->remove_all_actions('action_name', Hooks::PRIORITY_NEUTRAL);
```

### has_action
Check if any action has been registered for a hook.

* **tag** (string). The name of the action hook.
* **function_to_check** (Callable, optional). If omitted, returns boolean for whether the hook has anything registered. When checking a specific function, the priority of that hook is returned, or false if the function is not attached.
* _Will return a boolean or the hook priority._ When using the **$function_to_check** argument, this function may return a non-boolean value that evaluates to false (e.g.) 0, so use the === operator for testing the return value.

```php
// check if any callback is attached to "action_name"
$hooks->has_action('action_name');

// check if the callback "my_callback" is attached to "action_name" and returns it's priority if found
$hooks->has_action('action_name', 'my_callback');
```

### did_action
Retrieve the number of times an action has been fired.

* **tag** (string). The name of the action hook.
* _Will return an integer._

```php
// returns how many times do_action has been called for "action_name"
$hooks->did_action('action_name');
```

### disable_action / enable_action
Disable and enable and action or a specific action callback without removing it.

* **tag** (string). The name of the action hook.
* **function** (Callable, optional). Specific callback to disable/enable.
* **priority** (int, optional). Priority of the callback to disable/enable.
* _Will return true if the action has been successfully disabled/enabled._

```php
// disable all handlers on "action_name"
$hooks->disable_action('action_name');

// enable a specific handler on "action_name"
$hooks->enable_action('action_name', 'my_method');
```