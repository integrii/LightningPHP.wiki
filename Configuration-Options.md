## LightningPHP Configuration

Configuration which effects the functionality of LightningPHP or other GLOBALs settings should be added directly into the top section of index.php.

### Options

This is the webroot for your app.  We specify this as an absolute path to improve speed.
```
define('APPPATH', '/var/www/html/');
```

This is the path from which your models will be loaded with `$this->loadModel`.
```
define('MODELPATH', '/var/www/html/models/');
```

This is the path from which your views will be loaded with `$this->loadView`.
```
define('VIEWPATH', '/var/www/html/views/');
```

This is the path from which your controllers will be loaded.
```
define('CONTROLLERPATH', '/var/www/html/controllers/');
```

This is the path from which your libraries will be loaded with $this->loadLibrary.
```
define('LIBRARYPATH', '/var/www/html/libraries/');
```

This is the path from which your configs will be loaded with $this->loadConfig.
```
define('CONFIGPATH', '/var/www/html/configs/');
```

This is a comma separated list of models that will be loaded in the main class and all subclasses.
```
define('AUTOLOADMODELS', '');
```

This is a comma separated list of libraries that will be loaded in the main class and all subclasses.
```
define('AUTOLOADLIBRARIES', '');
```

This is a comma separated list of configs that will be loaded in the main class and all subclasses.
```
define('AUTOLOADCONFIGS', '');
```


### Globals

Other GLOBAL settings can be included in the section commented `GLOBALS CONFIGURATION` just below the `define` statements described here.
