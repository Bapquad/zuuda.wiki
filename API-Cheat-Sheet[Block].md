> *The block code of the widgets.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Use`
[static] Hold the block's information.

**Parameters**
* `$block_path:string` - The path string of the block. Required
* `$code_of:string` - The name of the third party. Optional

**Return**

Returns the new `Block` instance.

**Example**
```php
use Zuuda\Block;

$block = block::use('Widget\CommentBlock');
```
***
#### `Instance`
[non-static] Create the new block object.

**Parameter**
* Has no parameter.

**Return**

Returns the real `Block` object.

**Example**
```php
use Zuuda\Block;

$block = block::use('Widget\CommentBlock');
$comment = $block->instance();
```