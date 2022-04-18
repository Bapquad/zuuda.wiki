> *An utility for output the document with the dynamic variables.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Template`
[static] Create new `VarDoc` instance.

**Parameter**
* `$path:string` - The path of template. Required

**Return**

Returns the new `VarDoc` instance.

**Example**
```php
use Zuuda\VarDoc;

$doc = vardoc::template('./test/sample.tpl');
```
***
#### `TagOpen`
[non-static] Setup the open tag for variables.

**Parameter**
* `$tag:string` - The open tag. Required

**Return**

Returns the `VarDoc` instance.

**Example**
```php
use Zuuda\VarDoc;

$template = "./test/sample.tpl";
$open_tag = "{{";
$doc = vardoc::template($template)->tagOpen($open_tag);
```
The default open tag in `VarDoc` is `{{`.
***
#### `TagClose`
[non-static] Setup the close tag of variables.

**Parameter**
* `$tag:string` - The close tag. Required

**Return**

Returns the `VarDoc` instance.

**Example**
```php
use Zuuda\VarDoc;

$path = "./test/sample.tpl";
$close_tag = "}}";
$doc = vardoc::template($path)->tagClose($close_tag);
```
The default close tag in `VarDoc` is `}}`.
***
#### `Tags`
[non-static] Setup the tags for variables.

**Parameter**
* `$open_tag:string` - The open tag. Required
* `$close_tag:string` - The close tag. Required

**Return**

Returns the `VarDoc` instance.

**Example**
```php
use Zuuda\VarDoc;

$path = "./test/sample.tpl";
$doc = vardoc::template($path)->tags("{{", "}}");
```
***
#### `Assign`
[non-static] Assign the data into the template.

**Parameter**
* `$name:string` - The variable name. Required
* `$value:any` - The variable data. Required

**Return**

Returns the `VarDoc` instance.

**Example**
```php
use Zuuda\VarDoc;

$age = 32;
$path = "./test/sample.tpl";
$doc = vardoc::template($path)
  ->assign('name', "John Paul")
  ->assign(compact('age'));
```
***
#### `Build`
[non-static] Build the template to output document.

**Parameter**
* Has no parameter.

**Return**

Returns the output of document.

**Example**
```php
use Zuuda\VarDoc;

$path = "./test/sample.tpl";
$doc = vardoc::template($path)
  ->assign('name', "John Paul");

$out = $doc->build();
```
***
#### `Touch`
[non-static] Touch document to file.

**Parameter**
* `$path:string` - The string path. Required

**Return**

Returns number bytes that were writen to the file. or `FALSE` on failure.

**Example**
```php
use Zuuda\VarDoc;

vardoc::template("./test/sample.tpl")->touch("./store/user.txt");
```
***
#### `Store`
[non-static] Store the document to file.

**Parameter**
* `$path:string` - The path string. Required

**Return**

Returns the number of bytes that were written, or `FALSE` on failure.

**Example**
```php
use Zuuda\VarDoc;

vardoc::template("./test/sample.tpl")->store("./store/user.txt");
```