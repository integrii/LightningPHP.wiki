### Example View
```html
<html>
This is a test file.
This is the testContent variable contents: $testContent
</html>
```
### Getting started
Writing your own views can't be simpler and is very similar to most other MVC frameworks.  Create a .php file in your views folder and drop in your page, including PHP variables. 

### Add variables inline to your content
When variables are passed to your view, they will be broken out into flat variables.  Simply call them in your view file and they will be parsed on output.

### Loading views
When you are ready to display output and have an array of variables to feed into your view template, call the view using ``$this->loadView('yourView')``.  Output will be sent to the browser.
```php
$content['testContent'];
$this->loadView('main',$content);
```

