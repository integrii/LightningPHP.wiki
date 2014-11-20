## Overview

### Getting started
Find a pure class that you like on github and want to use in your application.  Make sure the class name does not conflict with any models, controllers or other libraries you already use in your application.

### Installation
Just copy the php class and everything it includes into a folder named the same thing as your class your libraries folder.  Make sure the class php file is named the same thing as the class to be loaded inside.  For example, if you wanted to install a class named testing, you would need a file located at ``html/libraries/testing/testing.php`` that has a class inside named ``testing``.  By putting each library in its own folder, we keep things organized and make sure all required files are kept together and do not conflict.

### Recommended Libraries
Some of the base recommended libraries/classes from github are below.

- Session Data: [phpSession](https://github.com/sirkris/phpSession)
- MySQL Integration: [PHP-MySQL-Class](https://github.com/a1phanumeric/PHP-MySQL-Class)

### Generic Example
- Download library files into ``html/libraries/example/``
- Ensure that ``html/libraries/example/example.php`` exists.
- Ensure that the main class is named 'example'.
- Load the library in your application using ``$this->loadLibrary('example')``
- Use the library in your application with ``$this->example->doStuff('parameter')``

### Session Library (sirkris/phpSession)
- Download sirkris/phpSession into html/libraries/session/
- Rename the session.class.php file to just session.php
- Load the library using ``$this->loadLibrary('session')``
- Use the library like so:
```php
$this->session->start();
$this->session->set('var','val');
$var = $this->session->get('var');
```

### MySQL Library (a1phanumeric/PHP-MySQL-Class)
A good first library to setup could be something to help with MySQL access.  Here is how you would do that. 

This library integration involves setting up a config file, changing the class to extend LightningPHP and finally editing the construct class to use our custom credentials instead of the ones passed.

- Download from [PHP-MySQL-Class by a1phanumeric](https://github.com/a1phanumeric/PHP-MySQL-Class) and save it to html/libraries/mysql/
- Rename the class.MySQL.php file to mysql.php
- Change the class to extend LightningPHP
```php
class MySQL extends LightningPHP {
```
- Edit the __construct function to connect with our credentials by changing this code below.  You could alternatively pass in a configuration array to the loadLibrary function, but this saves us from having to do that each time we load the library in our code.
```php
        function __construct($database, $username, $password, $hostname='localhost', $port=3306){
                $this->database = $database;
                $this->username = $username;
                $this->password = $password;
                $this->hostname = $hostname.':'.$port;

                $this->Connect();
        }
```
to this:
```php
        function __construct(){
                // Load our mysql config file
                $this->loadConfig('mysql');

                // Specify connection parameters
                $this->database = $this->getConfig('sqlDatabase');
                $this->username = $this->getConfig('sqlUsername');
                $this->password = $this->getConfig('sqlPassword');
                $this->hostname = $this->getConfig('sqlHostname').':'.$this->getconfig('sqlPort');
                
                // Connect to the database      
                $this->Connect();
        }
```
- Create a database config with your connection parameters at config/mysql.php
```php
$config['sqlDatabase'] = 'myDBName';
$config['sqlUsername'] = 'myDBUser';
$config['sqlPassword'] = 'mySQLPass';
$config['sqlHostname'] = 'my.data.base.com';
$config['sqlPort'] = 3306;

```
- When you are ready to use this library, load it like this:
``php
$this->loadLibrary('mysql');
``
- Then use your library's functions like this
``php
$this->MySQL->ExecuteSQL('query');
``
Further documentation on the Library is available on its [GitHub site](https://github.com/a1phanumeric/PHP-MySQL-Class).


### Library Usage Reminder
First, load the library into LightningPHP:
```php
$this->loadLibrary('libraryName');
```
Then, use the library functions inside.
```php
$this->$libraryName->myFunction('param');
```
