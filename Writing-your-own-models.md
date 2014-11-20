### Example Model
```php
<?php if(!defined('INDEX')){exit;}

class exampleModel extends LightningPHP {

	function __construct(){
	}

	function defaultContent() {

		$text = 'Welcome to LightningPHP.  To get started, check the README.md file.';
		return $text;
	}

}
```

### Create the file
Create a file for the model you want in the appropriate html/models/ folder.  Name the file the same thing as the model class you will be creating.  For example, the ``data`` model class must be a file located at ``models/data.php``.


### Secure from external execution
To ensure that your code is not ran without first being executed under the LightningPHP index.php, it is best to add the following line to the top of every php file in your application.  INDEX is defined inside LightningPHP, therefore this file will not run without being called from LightningPHP.
```php
<?php if(!defined('INDEX')){exit;}                                                       
```

### Extend LightningPHP
When creating your class, be sure to properly extend LightningPHP.  An example class is shown below.  All models and controllers should extend LightningPHP. 
```php
class testing extends LightningPHP {
    public function __construct(){
    }
}                                            
```