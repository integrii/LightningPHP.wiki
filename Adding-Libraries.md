## Overview

### Recommended Libraries
Because LightningPHP tries to not take the kitchen sink approach to framework design, you will need to use the many publicly available PHP classes on the web.  Some of the base recommended ones are below.

- Session Data: [phpSession](https://github.com/sirkris/phpSession)
- MySQL Integration: [PHP-MySQL-Class](https://github.com/a1phanumeric/PHP-MySQL-Class)


## Example Integrations

### Session Library (sirkris/phpSession)
- Clone sirkris/phpSession into a file on your computer.
- Rename the session.class.php file to just session.php
- Place the file in your libraries folder
- Edit the class of the file to extend LightningPHP:
```
class Session extends LightningPHP
```
- Load the library using ``$this->loadModel('session')``
- Use the library like so:
```
$this->session->start();
$this->session->set('var','val');
$var = $this->session->get('var');
```

### MySQL Library (a1phanumeric/PHP-MySQL-Class)
A good first library to setup would be something to help with MySQL access.  Here is how you would do that. 

This library integration involves setting up a config file, changing the class to extend LightningPHP and finally editing the construct class to use our custom credentials instead of the ones passed.

- Download the class.MySQL.php file from [PHP-MySQL-Class by a1phanumeric](https://github.com/a1phanumeric/PHP-MySQL-Class) and save it in your libraries folder with the name ``mysql.php``.
- Edit the class definition from this:
``
class MySQL {
``
to this:
``
class MySQL extends LightningPHP {
``
- Edit the __construct function to connect with our credentials by changing this code below:
```
        function __construct($database, $username, $password, $hostname='localhost', $port=3306){
                $this->database = $database;
                $this->username = $username;
                $this->password = $password;
                $this->hostname = $hostname.':'.$port;

                $this->Connect();
        }
```
to this:
```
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
```
$config['sqlDatabase'] = 'myDBName';
$config['sqlUsername'] = 'myDBUser';
$config['sqlPassword'] = 'mySQLPass';
$config['sqlHostname'] = 'my.data.base.com';
$config['sqlPort'] = 3306;

```
- When you are ready to use this library, load it like this:
``
$this->loadLibrary('mysql');
``
- Then use your library's functions like this
``
$this->mysql->ExecuteSQL('query');
``
Further documentation on the Library is available on its [GitHub site](https://github.com/a1phanumeric/PHP-MySQL-Class).








