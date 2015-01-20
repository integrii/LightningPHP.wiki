LightningPHP has only the core commands you need for OOP MVC out of the box.


## MVC Loading
###loadModel
*Loads a model file.*

```php
$this->loadModel('myModel',$arguments);
```

This loads a model from the ``html/models/myModel.php`` file into the main object at ``$this->myModel``.  An optional `$arguments` array can be passed which will be loaded with the model when it is created.  The array is passed to the `__construct()` function as arguments.

It is possible to specify a third string as an argument.  If specified, the model loaded will instantiated as the specified name.

###loadView
*Loads a view file.*
```php
$content['string1'];
$content['string2'];
$this->loadView('myView',$content);
```

This loads a view with the optionally specified hashmap.  Any PHP variables in the loaded view will be parsed into the values of the hashmap passed.  Output will be sent to the browser as soon as this happens.
###loadController
*Loads a controller file.*

```php
$this->loadController('myController',$arguments);
```

This loads a controller from the ``html/controller/myController.php`` file into the main object at ``$this->myController``.
###loadLibrary
*Loads a library file.*

```php
$this->loadLibrary('myLibrary',$arguments,$className);
```

This loads the class myLibrary from the ``html/libraries/myLibrary/myLibrary.php`` file into the main object at ``$this->myLibrary`` or ``$this->$className`` if specified..

It is possible to specify a third string as an argument.  If specified, the library loaded will instantiated as the specified name.

###loadConfig
*Loads a configuration file from disk.*

```php
$this->loadConfig('myConfig');
```

This loads a configuration file from the html/config/myConfig.php file into the main configuration hashmap.  Values that try to redefine the same hashmap key will overwrite each other.


###getConfig
*Fetches a configuration value from the configuration hashmap.*

```php
$myOption = $this->getConfig('myOption');
```

The ``$config['myOption']`` value will be returned and set to ``$myOption`` int the example above.


###loadArgs
*Load arguments from a URL: (myapp.com/controller/function/arg1/arg2/arg3)*

```php
$args = $this->loadArgs();
```

The function code will return an array containing ``'arg1,'arg2','arg3'`` and set it to $args.  The following code will return a string set to `arg1`.

```php
$this->loadArgs(1);
```
