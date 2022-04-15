> *Handle the output of view.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieve the singleton instance of `Html`.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Html`.

**Example**
```php
use Zuuda\Html;

$html = html::instance();
```
***
#### `GetInstance`
[static] Retrieve the singleton instance of `Html`.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton instance of `Html`.

**Example**
```php
use Zuuda\Html;

$html = html::getInstance();
```
***
#### `Link`
[static] Output the link html.

**Parameter**
* `$text:string` - The text show as the link. Required
* `$path:string` - The path target to. Required

**Return**

Returns the output of the link.

**Example**
```php
use Zuuda\Html;

$link = html::instance()->link("here", "http://example.com");
```
***
#### `Asset`
[static] Retrieve the asset path.

**Parameter**
* `$path:string` - The path would converted to asset path. Required

**Return**

Returns the string of asset path.

**Example**
```php
use Zuuda\Html;

echo html::instance()->asset('image.jpg');
```
***
#### `AssetPath`
[static] Retrieve the path of asset.

**Parameter**
* `$path:string` - The path would converted to asset path. Required

**Return**

Returns the path string of asset.

**Example**
```php
use Zuuda\Html;

echo html::instance()->assetPath('image.jpg');
```
***
#### `IncludeJs`
[static] Output the include the javascript tag.

**Parameter**
* `$path:string` - The javascript path. Required

**Return**

Returns the output of the tag includes the javascript.

**Example**
```php
use Zuuda\Html;

html::instance()->includeJs('script');
```
***
#### `IncludeCss`
[static] Output the html tag include css.

**Parameter**
* `$path:string` - The path string of the css path. Required

**Return**

Returns the html tag include css file.

**Example**
```php
use Zuuda\Html;

html::instance()->includeCss('style');
```
***
#### `IncludeImg`
[static] Output the html tag includes the image.

**Parameters**
* `$path:string` - The path of image. Required
* `$alt_text:string` - The alternate text of image. Required

**Return**

Returns the html tag include images.

**Example**
```php
use Zuuda\Html;

html::instance()->includeImg('logo.jpg', "logo");
```
***
#### `IncludeGif`
[static] Output the html tag include the GIF image.

**Parameters**
* `$path:string` - The path of GIF image. Required
* `$alt_text:string` - The alternate text of image. Required

**Return**

Returns the html tag include GIF image.

**Example**
```php
use Zuuda\Html;

html::instance()->includeGif('anime', "The anime photo");
```
***
#### `IncludePng`
[static] Output the html tag include PNG image.

**Parameter**
* `$path:string` - The path of the PNG image. Required
* `$alt_text:string` - The alternate text of image. Required

**Return**

Returns the html tag include PNG image.

**Example**
```php
use Zuuda\Html;

html::instance()->includePng('trans', "The png image");
```
***
#### `IncludeJpg`
[static] Output the html tag include JPG image.

**Parameter**
* `$path:string` - The path of the JPG image. Required
* `$alt_text:string` - The alternate text of image. Required

**Return**

Returns the html tag include JPG image.

**Example**
```php
use Zuuda\Html;

html::instance()->includeJpg('photo', "The avatar photo");
```
***
#### `IncludeJpeg`
[static] Output the html tag include the JPEG image.

**Parameter**
* `$path:string` - The path of the JPEG image. Required
* `$alt_text:string` - The alternate text of image. Required

**Return**

Returns the html tag include the JPEG image.

**Example**
```php
use Zuuda\Html;

html::instance()->includeJpeg('photo', "The avatar photo");
```
***
#### `Write`
[static] Write the content.

**Parameter**
* `$content:string` - The content would be written. Required

**Return**

Returns the `NULL` value.

**Example**
```php
use Zuuda\Html;

html::instance()->write("Hello world!");
```
***
#### `Json`
[static] Output the json.

**Parameter**
* `$data:array` - The data array want to output. Required

**Return**

Returns the json string.

**Example**
```php
use Zuuda\Html;

html::instance()->json(array('status'=>1));
```