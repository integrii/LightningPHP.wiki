### Getting started
Find a pure class that you like on github and want to use in your application.  Make sure the class name does not conflict with any models, controllers or other libraries you already use in your application.

### Installation
Just copy the php class and everything it includes into a folder named the same thing as your class your libraries folder.  Make sure the class php file is named the same thing as the class to be loaded inside.  For example, if you wanted to install a class named testing, you would need a file located at ``html/libraries/testing/testing.php`` that has a class inside named ``testing``.  By putting each library in its own folder, we keep things organized and make sure all required files are kept together and do not conflict.

### Usage
First, load the library into LightningPHP:
```
$this->loadLibrary('libraryName');
```
Then, use the library functions inside.
```
$this->$libraryName->myFunction('param');
```
