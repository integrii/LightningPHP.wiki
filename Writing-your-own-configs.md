### Example Config
```php
<?php
$config['setting1'] = 'value1';
$config['setting2'] = 'value2';
```
### Getting started
Writing configs is very simple and similar to other frameworks.  You are basically populating the $config with associative values.  As config files are loaded, the contents within are loaded into the framework and are available to get getConfig function.

### Create the file
Create a .php file in the configs directory named something descriptive.  For example, if you were loading a mysql config, a good file name would be mysql.php.  When you want to load this config into memory, call ``$this->loadConfig('mysql')``.

### Fetching configuration options
Once your configuration file is loaded with ``$this->loadConfig()``, fetch a configuration option using ``$this->getConfig('optionName')``.
```php
$this->loadConfig('mysql')
$hostname = $this->getConfig('mysql-hostname');
```