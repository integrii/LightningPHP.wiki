### Example Controller
```php
<?php if(!defined('INDEX')){exit;}


// LightningPHP Controller Class

class main extends LightningPHP {

	function __construct(){
	}

	function main() {


		// Load an example model
		$this->loadModel('exampleModel');

		// Fetch test content from our example model
		$content['text'] = $this->exampleModel->defaultContent();

		// Load an example view
		$this->loadView('main',$content);
	}

}
```

### Create the file
Create a file for the controller you want in the appropriate ``html/controllers/`` folder.  Name the file the same thing as the controller class you will be creating.  For example, the 'main' controller class must be a file located at ``controllers/main.php``.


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

### Use a main method
By default, LightningPHP looks for the main function in all controller classes that are loaded and executes them.  This means that if no controller is found in the request URL, the 'main' controller is loaded and the 'main' method within it is called.  Your controller classes should always contain a 'main' method like the one shown below.
```php
class main extends LightningPHP {
    public function __construct(){
    }
    public function main() {
    }
}                                            
```