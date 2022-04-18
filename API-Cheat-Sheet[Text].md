> *An utility for processing the text.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Instance`
[static] Retrieves the new `Text` instance.

**Parameter**
* `$data:string` - The data string. Optional

**Return**

Returns the `Text` instance.

**Example**
```php
use Zuuda\Text;

$greet = text::instance("Hello world!");
```
***
#### `StripSlashesDeep`
[non-static] Clear the backslashes of the string.

**Parameter**
* Has no parameter.

**Return**

Returns the string with backslashes striped off.

**Example**
```php
use Zuuda\Text;

$greet = text::instance("This is John's CV resume.");
echo $greet->stripSlashesDeep();
```
***
#### `UrlDecode`
[non-static] Decodes the URL-encoded string.

**Parameter**
* `$encoded_str:string` - The encoded string. Optional

**Return**

Returns the URL-encoded string.

**Example**
```php
use Zuuda\Text;

$str = text::instance("John+Paul");
echo $str->urlDecode();
echo $str->urlDecode("Margaret+Page");
```
***
#### `UrlEncode`
[non-static] Encode the string to URL-encoded string.

**Parameter**
* `$value:string` - The string to be encoded. Optional

**Return**

Returns the URL-encoded string.

**Example**
```php
use Zuuda\Text;

$str = text::instance("John Paul");
echo $str->urlEncode();
echo $str->urlEncode("Margaret Page");
```
***
#### `RawUrlDecode`
[non-static] Decode the URL-encoded string.

**Parameter**
* `$encoded_str:string` - The URL-encoded string. Optional

**Return**

Returns the decoded URL string.

**Example**
```php
use Zuuda\Text;

$str = text::instance("John%20john%40example.com");
echo $str->rawUrlDecode();
echo $str->rawUrlDecode("Margaret%20margaret%40example.com");
``` 
***
#### `RawUrlEncode`
[non-static] Encode the string to URL-decoded string.

**Parameter**
* `$value:string` - The string to be encoded. Optional

**Return**

Returns the URL-encoded string.

**Example**
```php
use Zuuda\Text;

$str = text::instance("join@example.com");
echo $str->rawUrlEncode();
echo $str->rawUrlEncode("margaret@example.com");
```
***
#### `ToObject`
[non-static] Parses the data to object.

**Parameter**
* `$json_str:string` - The json string. Required

**Return**

Returns the object.

**Example 01: Retrieves the object.**
```php
use Zuuda\Text;

$json_str = '{"name":"Join Paul","age":32}';
$obj = text::instance()->toObject($json_str);
```
**Example 02: Retrieves the object.**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age":32}';
$text = text::instance($json_str);
$obj = $text->json()->toObject();
```
**Example 03: Make json output**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age":32}';
$text = text::instance($json_str)->toObject();  // Make the output with json
$obj = $text->json();
```
***
#### `ToArray`
[non-static] Retrieves the data array.

**Parameter**
* `$data:string` - The data string. Required

**Return**

Returns the data array.

**Example 01 - Retrieves array from json string**
```php
use Zuuda\Text;

$json_str = '{"name": "Join Paul", "age": 32}';
text::instance()->json()->toArray($json_str);
```
**Example 02 - Retrieves the array from string**
```php
use Zuuda\Text;

$name = text::instance()->toArray("John Paul");
print_r($name);
```
**Example 03 - Retrieves array from string data.**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age":32}';
$user = text::instance($json_str)->toObject()->toArray();
print_r($user);

$user = text::instance($json_str)->json()->toArray();
print_r($user);
```
**Example 04 - Make output with json**
```php
use Zuuda\Text;

$json_str = '{"name": "John Paul", "age": 32}';
$text = text::instance($json_str)->toArray();
$user = $text->json();
print_r($user);
```
***
#### `Json`
[static] Retrieves the object from json string.

**Parameter**
* `$data:any` - The data string or data array. Optional

**Return**

Returns the JSON data.

**Example 01 - Retrieves the data array**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age": 32}';
$user = text::instance($json_str)->toArray()->json();
print_r($user);
```
**Example 02 - Retrieves the data object**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age": 32}';
$user = text::instance($json_str)->toObject()->json();
var_dump($user);
```
**Example 03 - Output with json**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age":32}';
$text = text::instance($json_str)->json();
$user = $text->toArray();
print_r($user);
```
**Example 04 - Make the json string**
```php
use Zuuda\Text;

$user = array("name"=>"John Paul", "age"=>32);
$json_str = text::instance()->json($user);
echo $json_str;
```
**Example 05 - Retrieves the data**
```php
use Zuuda\Text;

$json_str = '{"name":"John Paul", "age":32}';

// Get data array.
$user = text::instance()->toArray()->json($json_str);
print_r($user);

// Get data object.
$user = text::instance()->json($json_str);
var_dump($user);
```
***
#### `JsonEncode`
[non-static] Encode data to the json string.

**Parameter**
* `$data:array` - The data to be converted into JSON string. Required

**Return**

Returns the JSON string.

**Example**
```php
use Zuuda\Text;

$user = array('name' => "John Paul", 'age' => 32);
echo text::instance()->jsonEncode($user);
```
***
#### `JsonDecode`
[non-static] Decodes the JSON string to data.

**Parameter**
* `$json_str:string` - The JSON string to be converted. Required

**Return**

Returns decoded data array.

**Example**
```php
use Zuuda\Text;

$json_str1 = '{"name":"John Paul", "age":32}';
$user1 = text::instance()->jsonDecode($json_str1);

$json_str2 = '{"name":"Margaret Page", "age":23}';
$user2 = text::instance($json_str2)->jsonDecode();
```
***
#### `BuildQuery`
[static] Build the query string.

**Parameter**
* `$data:array` - The data to be built. Required
* `$prefix:string` - The prefix of number key. Optional

**Return**

Returns the `Text` instance.

**Example 01**
```php
use Zuuda\Text;

$data = array("Apple", "Banana", "Coconut");
$tree = text::instance()->buildQuery($data, "tree_")->__toString();

echo $tree;
```
**Example 02**
```php
use Zuuda\Text;

$data = array('name' => "John Paul", 'age' => 32);
$user = text::instance()->buildQuery($data)->__toString();

echo $user;
```
***
#### `ParseUrl`
[non-static] Parse the URL to components.

**Parameter**
* `$url:string` - The url string to be parsed. Optional

**Return**

Returns the component of URL string.

**Example 01**
```php
use Zuuda\Text;

$url = "http://username:password@hostname:9090/path?arg=value#anchor";
$com = text::instance($url)->parseUrl();
print_r($com);
```
**Example 02**
```php
use Zuuda\Text;

$url = "http://username:password@hostname:9090/path?arg=value#anchor";
$com = text::instance()->parseUrl($url);
print_r($com);
```
***
#### `ParseStr`
[non-static] Parse the string to data.

**Parameter**
* `$str:string` - The string to be parsed. Optional

**Return**

Returns the data array.

**Example 01**
```php
use Zuuda\Text;

$str = "name=John Paul&attr[]=1234&attr[]=5678";
$data = text::instance($str)->parseStr();

print_r($data);
```
**Example 02**
```php
use Zuuda\Text;

$str = "name=John Paul&attr[]=1234&attr[]=5678";
$data = text::instance()->parseStr($str);

print_r($data);
```
***
#### `ParseIni`
[non-static] Parse the ini text to data.

**Parameter**
* `$ini:string` - The INI string. Optional

**Return**

Returns the parsed data array.

**Example 01**
```php
use Zuuda\Text;

$ini = '
[names]
me = "John"
you = "Margaret"

[mails]
first = "john@example.com"
second = "margaret@example.com"
';

$data = text::instance($ini)->parseIni();
print_r($data);
```
**Example 02**
```php
use Zuuda\Text;

$ini = '
[names]
me = "John"
you = "Margaret"

[mails]
first = "john@example.com"
second = "margaret@example.com"
';

$data = text::instance()->parseIni($ini);
print_r($data);
```
***
#### `ParseIniFile`
[non-static] Parse the *.ini* file to data.

**Parameter**
* `$path:string` - The *.ini* file path. Required

**Return**

Returns the parsed data array.

**Example**
```php
use Zuuda\Text;

$ini = "./stmp/conf.ini";
$data = text::instance()->parseIniFile($ini);

print_r($data);
```
***
#### `Base64EncodeFromBlob`
[non-static] Encode base64 from the blob.

**Parameter**
* `$blob:binary` - The blob of file. Required

**Return**

Returns the `Text` instance.

**Example**
```php
use Zuuda\Text;

$blog = file_get_content('./test/sample.txt');
$text = text::instance()->base64EncodeFromBlob($blog);

$base64 = $text->__toString();
```
***
#### `Base64EncodeFromFile`
[non-static] Encode base64 from file.

**Parameter**
* `$path:string` - The path of file. Required

**Return**

Returns the `Text` instance.

**Example**
```php
use Zuuda\Text;

$blog = file_get_content('./test/sample.txt');
$text = text::instance()->base64EncodeFromBlob($blog);

$base64 = $text->__toString();
```
***
#### `Base64Decode`
[non-static] Decode the base64-encoded data.

**Parameter**
* `$base64encode:string` - The base64-encoded string. Optional

**Return**

Returns the base64-decoded data.

**Example 01**
```php
use Zuuda\Text;

$path = "./test/sample.txt";
$text = text::instance()->base64EncodeFromFile($path);
$data = $text->base64Decode();
```
**Example 02**
```php
use Zuuda\Text;

$path = "./test/sample.txt";
$text = text::instance()->base64EncodeFromFile($path);
$encode = $text->__toString();

$data = text::instance()->base64Decode($encode);
```