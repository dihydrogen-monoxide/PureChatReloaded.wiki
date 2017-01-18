#Custom Tag
###Creating Custom Tag Class

To create create a custom tag simply implement ``_64FF00\PureChat\Tags\CustomTagInterface`` onto any desired class but it is highly recommend to use a separate class rather then the base class

```php
<?php
/* Made By Thunder33345 */
namespace my\plugin;

use _64FF00\PureChat\Tags\CustomTagInterface;

class CustomTag implements CustomTagInterface
{
  public function onAdd() { }

  public function onError($code) { }

  public function onRemove($code = 0) { }

  public function getPrefix(): string { }

  public function getAllTags(): array { }
}
```

Lets start from the basic

``onAdd()`` gets called when your tag is successfully added (examples usage: set up fireworks!)

``onError()`` gets called when there a issue in adding it, the $code provides insight to what gone wrong you can get more detail via ``_64FF00\PureChat\Errors\ErrorHelper::getDetails($code)`` 

``onRemove()`` gets called when your class have been removed the $code represent what the error is (use ErrorHelper)

``getPrefix()`` defines should return what the prefix of the class is, it is required to be lower cased, alphanumerical only and at least 3 character long IF said tag is "example" user should use {example_(suffix)}

``getAllTags()`` returns an array of tag tag, it should follow the format of ``[ "suffix"=>"funcName", "secondsuffix"=>"secondFuncName" ]``

####About getAllTags

[TODO]

###Registering Custom Tag To PureChat

[TODO]