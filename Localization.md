> *Localization allow you config the multiple language by setting and retrieve the string from language file.*

### Introduction
The language files stored in ./locates folder. Inside that there are so many various language files.

All the language files return array store translation key-value pairs
```php
{
  return array(
    'welcome' => 'xin chao'
  );
}
```
### How to retrieve translated string
Display the translate key in the template like as the following example
```php
<h1><?= __("welcome") ?></h1>
```