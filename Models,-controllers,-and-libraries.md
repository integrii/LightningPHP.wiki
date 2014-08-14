### Creating your own Models, Controllers or Library files
Writing your own models, controllers, and libraries is easy!  Libraries are different than controllers and models because they contain third party classes you wish to use in your application.

### Create the file
Create a file for the model, view or controller you want in the appropriate matching folder.  Name the file the same thing as your model, view or controller class you will be creating.  For example, the 'main' controller class must be a file located at controllers/main.php.


### Secure from external execution
To ensure that your code is not ran without first being executed under the LightningPHP index.php, it is best to add the following line to the top of every php file in your application.
```
<?php if(!defined('INDEX')){exit;}                                                       
```

### Extend LightningPHP
When creating your class, be sure to properly extend LightningPHP.  An example class is shown below.  All models, views and controllers should extend LightningPHP.  Libraries do not have to extend LightningPHP, but they will be unable to load models or configs within them until they do.
```
class testing extends LightningPHP {
    public function __construct(){
    }
}                                            
```

### Use a main method for controllers
By default, LightningPHP looks for the main function in all controller classes that are loaded and executes them.  If no controller is found in the request URL, the 'main' controller is loaded and the 'main' method within it is called.  This means your controller classes should always contain a 'main' method like shown below.
```
class main extends LightningPHP {
    public function __construct(){
    }
    public function main() {
    }
}                                            
```
