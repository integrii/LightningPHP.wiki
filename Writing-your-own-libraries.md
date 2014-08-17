### Example Library
```
<?php if(!defined('INDEX')){exit;}

class exampleLibrary extends LightningPHP {

    function loadText() {

        $text = "Welcome to LightningPHP.  To get started, check the README.md file.";
        return $text;

    }

}
```
### Use a subdirectory under libraries
Libraries can contain a lot of files they need relative to their path.  To keep things organized, each library is kept within a folder that matches its name.  A library named testLib would be saved to ``html/libraries/testLib/testLib.php`` and would contain a class inside named ``testLib``.


### Create the file
Create a file for the library you want in the appropriate ``html/libraries/yourLibraryName/`` folder.  Name the file the same thing as the library class you will be creating.  For example, the 'extras' library class must be a file located at ``libraries/extras/extras.php``.


### Secure from external execution
To ensure that your code is not ran without first being executed under the LightningPHP index.php, it is best to add the following line to the top of every php file in your application.  INDEX is defined inside LightningPHP, therefore this file will not run without being called from LightningPHP.
```
<?php if(!defined('INDEX')){exit;}                                                       
```

