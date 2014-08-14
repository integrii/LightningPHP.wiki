### Getting started
Writing configs is very simple and similar to other frameworks.  You are basically populating the $config with associative values.  As config files are loaded, the contents within are loaded into the framework and are available to get getConfig function.

### Writing configs
Create a .php config file in the config directory and populate it with your configuration options in the style below.
```
<?php
$config['setting1'] = 'value1';
$config['setting2'] = 'value2';
```