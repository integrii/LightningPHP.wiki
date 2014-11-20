# Example Application
LightningPHP is as simple as OOP PHP gets.  At it's core, just a single index.php file.  It loads fastest that way.  Take a look at the below example application.

```
html/
  |-index.php
  |---models/
  |  `-exampleModel.php
  |---views/
  |  `-main.php
  |---controllers/
  |  `-main.php
  |---configs/
  |  `-example.php
  `---libraries/
     `---exampleLibrary/
        `-exampleLibrary.php


```
## An Example Config
```php
$config['testConfigItem'] = "testConfigSetting";
```
## An Example Controller
```php
class main extends LightningPHP {
	function main() {
		// Load pretty input arguments (site.com/controller/function/arg1/arg2/arg3
		$args = $this->loadArgs();
		// $args now has an array with arg1,arg2,arg3 in it
		$args = $this->loadArgs(1);
		// $args now has a string with arg1 in it

		// Load a configuration file
		$this->loadConfig('example');
		$testConfigItem = $this->getConfig('testConfigItem');
		// $testConfigItem now has the content: "testConfigSetting"

		// Load an example model
		$this->loadModel('exampleModel');

		// Fetch test content from our example model
		$content['text'] = $this->exampleModel->testContent();

		// Load an example view
		$this->loadView('main',$content);
		// A webpage containing the content from the exampleLibrary is now displayed to the user.
	}
}
```
## An Example Model
```php
class exampleModel extends LightningPHP {
	function testContent() {
		// Load an example library
		$this->loadLibrary('exampleLibrary');

		// Load text from example library
		$text = $this->exampleLibrary->loadText();
		return $text;
	}

}
```
## An Example View
```php
<?php
echo $text;
?>
```
## An Example Library
```php
class exampleLibrary extends LightningPHP {
	function loadText() {
		$text = "Welcome to LightningPHP.  To get started, check the README.md file.";
		return $text;
	}
}
```