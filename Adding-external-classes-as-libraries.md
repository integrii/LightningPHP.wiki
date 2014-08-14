### Getting started
Find a pure class that you like on github and want to use in your application.  Make sure the class name does not conflict with any models, controllers or other libraries you already use in your application.

### Installation
Just copy the php class and everything it includes into your libraries folder.  Make sure the file is named the same thing as the class inside.

### Usage
First, load the library into LightningPHP:
```
$this->loadLibrary('libraryName');
```
Then, use the library functions inside.
```
$this->$libraryName->myFunction('param');
```
