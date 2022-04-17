### Methods
#### `GreaterOr`
[non-static] Makes the greater or query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greateror(
  array('id', 1234), 
  array('time', 123456789),
);
```
**Example 02**
```php
$this->model->greateror(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `GreaterThanOr`
[non-static] Makes the query with greater than or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOr(
  array('id'   => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->greaterThanOr(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `GreaterThanOrEqualOr`
[non-static] Makes the query with greater than or equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOrEqualOr(
  array('id'   => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->greaterThanOrEqualOr(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
***
#### `InOr`
[non-static] Makes the query with in or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->inOr(
  array('id' => array(1230, 1231, 1232, 1233)), 
  array('user' => array(3210, 3212, 3213))
);
```
**Example 02**
```php
$this->model->inOr(array(
  'id' => array(1230, 1232, 1233, 1234), 
  'user' => array(3210, 3212, 3213)
));
```
***
#### `IsOr`
[non-static] Makes the query with is or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isOr(
  array('id' => 1234), 
  array('name' => "John Paul")
);
```
**Example 02**
```php
$this->model->isOr(array(
  'id'   => 1234, 
  'name' => "John Paul"
));
```
***
#### `IsNotOr`
[non-static] Makes the query with is not or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotOr(
  array('id' => 1234), 
  array('name' => "John Paul")
);
```
**Example 02**
```php
$this->model->isNotOr(array(
  'id' => 1234, 
  'name' => "John Paul"
));
```
***
#### `IsNotNullOr`
[non-static] Makes the query with is not null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotNullOr('id', 'name', 'description');
```
**Example 02**
```php
$this->model->isNotNullOr(array('id', 'name'));
```
***
#### `IsNullOr`
[non-static] The query with is null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNullOr('id', 'name', 'description');
```
**Example 02**
```php
$this->model->isNullOr(array('name', 'description'));
```
***
#### `LessOr`
[non-static] Makes the query with less or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessOr(array(
  'id' => 1234, 
  'item' => 123456789
));
```
***
#### `LessThanOr`
[non-static] Makes the query with less than or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessThanOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `LessThanOrEqualOr`
[non-static] Makes the query with less than or equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOrEqualOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->lessThanOrEqualOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `LikeOr`
[non-static] Makes the query with like or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->likeOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->likeOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotOr`
[non-static] Makes the query with not or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->notOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotBetweenOr`
[non-static] Makes the query with not between or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notBetweenOr(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
**Example 02**
```php
$this->model->notBetweenOr(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
***
#### `NotEqualOr`
[non-static] Makes the query with not equal or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notEqualOr(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->notEqualOr(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `NotInOr`
[non-static] Makes the query with not in or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notInOr(
  array('id' => array(1230, 1231, 1232)), 
  array('user' => array(3210, 3211, 3212))
);
```
**Example 02**
```php
$this->model->notInOr(array(
  'id' => array(1230, 1231, 1232), 
  'user' => array(3210, 3211, 3212)
));
```
***
#### `NotLikeOr`
[non-static] Makes the query with not like or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notLikeOr(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 02**
```php
$this->model->notLikeOr(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
***
#### `NotNullOr`
[non-static] Makes the query with not null or.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notNullOr('id', 'name');
```
**Example 02**
```php
$this->model->notNullOr(array('id', 'name'));
```
***
#### `BetweenOn`
[non-static] Makes the query with between on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->betweenOn('id', array(1230, 1234));
```
**Example 02**
```php
$model->betweenOn(array(
  array('id' => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
***
#### `WhereOn`
[non-static] Makes the query with where on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->whereOn('id', 1234);
```
**Example 02**
```php
$model->whereOn('id', '=', 1234);
```
**Example 03**
```php
$model->whereOn('id', '==', 1234);
```
**Example 04**
```php
$model->whereOn('id', '===', 1234);
```
**Example 05**
```php
$model->whereOn('id', '!=', 1234);
```
**Example 06**
```php
$model->whereOn('id', '>', 1234);
```
**Example 07**
```php
$model->whereOn('id', '>=', 1234);
```
**Example 08**
```php
$model->whereOn('id', '<', 1234);
```
**Example 09**
```php
$model->whereOn('id', '<=', 1234);
```
**Example 10**
```php
$model->whereOn('id', 'between', 1230, 1234);
```
**Example 11**
```php
$model->whereOn('id', 'equal', 1234);
```
**Example 12**
```php
$model->whereOn('id', 'greater than', 1234);
```
**Example 13**
```php
$model->whereOn('id', 'greater than or equal', 1234);
```
**Example 14**
```php
$model->whereOn('id', 'is', 1234);
```
**Example 15**
```php
$model->whereOn('id', 'in', 1230, 1231, 1232, 1233, 1234);
```
**Example 16**
```php
$model->whereOn('name', 'in', array("apple", "banana", "coconut"));
```
**Example 17**
```php
$model->whereOn('id', 'is not', 1234);
```
**Example 18**
```php
$model->whereOn('id', 'is not', NULL);
```
**Example 19**
```php
$model->whereOn('id', 'less than', 1234);
```
**Example 20**
```php
$model->whereOn('id', 'less than or equal', 1234);
```
**Example 21**
```php
$model->whereOn('name', 'like', "%ppl%");
```
**Example 22**
```php
$model->whereOn('id', 'not', 1234);
```
**Example 23**
```php
$model->whereOn('id', 'not', NULL);
```
**Example 24**
```php
$model->whereOn('id', 'not equal', 1234);
```
**Example 25**
```php
$model->whereOn('id', 'not in', 1230, 1231, 1232, 1233);
```
**Example 26**
```php
$model->whereOn('name', 'not in', array("apple", "banana", "coconut"));
```
**Example 27**
```php
$model->whereOn('id', 'not like', "%ppl%");
```
**Example 28**
```php
$model->whereOn('id', '`Category`.`user_id`');
```
**Example 29**
```php
$model->whereOn(array(
  array('id', '==', '`Category`.`user_id`'), 
  array('id', 'between', array(1230, 1234))
));
```
**Example 30**
```php
$model->whereOn(array(
  array('id', '=', '`Category`.`user_id`'), 
  array('id', 'between', 1230, 1234)
));
```
***
#### `EqualOn`
[non-static] Makes the query with equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->equalOn('id', 1234);
```
**Example 02**
```php
$model->equalOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->equalOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->equalOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterOn`
[non-static] Makes the query with greater on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterOn('id', 1234);
```
**Example 02**
```php
$model->greaterOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->greaterOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->greaterOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOn`
[non-static] Makes the query with greater than on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterThanOn('id', 1234);
```
**Example 02**
```php
$model->greaterThanOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$model->greaterThanOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$model->greaterThanOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOrEqualOn`
[non-static] Makes the query with greater than or equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->greaterThanOrEqualOn('id', 1234);
```
**Example 02**
```php
$model->greaterThanOrEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->greaterThanOrEqualOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->greaterThanOrEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `InOn`
[non-static] Makes the query with `IN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->inon('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 02**
```php
$model->inon('id', array(1230, 1231, 1232, 1233));
```
**Example 03**
```php
$model->inon(array(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(1230, 1231, 1232, 1233))
));
```
***
#### `IsOn`
[non-static] Makes the query with `IS` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->ison('id', 1234);
```
**Example 02**
```php
$model->ison(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->ison(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->ison(array(
  array('id' => 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotOn`
[non-static] Makes the query with `IS NOT` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->isNotOn('id', 1234);
```
**Example 02**
```php
$model->isNotOn(
  'id' => 1234, 
  'time' => 123456789
);
```
**Example 03**
```php
$model->isNotOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->isNotOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotNullOn`
[non-static] Makes the query with is not null on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->isNotNullOn('id');
```
**Example 02**
```php
$model->isNotNullOn('id', 'name');
```
**Example 03**
```php
$model->isNotNullOn(array('id', 'name'));
```
***
#### `IsNullOn`
[non-static] Makes the query with IS NULL on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$mode->isNullOn('id');
```
**Example 02**
```php
$model->isNullOn('id', 'name');
```
**Example 03**
```php
$model->isNullOn(array('id', 'name'));
```
***
#### `LessOn`
[non-static] Makes the query with less on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessOn('id', 1234);
```
**Example 02**
```php
$model->lessOn(
  array('id', 1234), 
  array('time', 123456789)
);
```
**Example 03**
```php
$model->lessOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->lessOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOn`
[non-static] Makes the query with less than on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessThanOn('id', 1234);
```
**Example 02**
```php
$model->lessThanOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->lessThanOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->lessThanOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOrEqualOn`
[non-static] Makes the query with less than or equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->lessThanOrEqualOn('id', 1234);
```
**Example 02**
```php
$model->lessThanOrEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->lessThanOrEqualOn(array(
  'id' => 1234, 
  'item' => 123456789
));
```
**Example 04**
```php
$model->lessThanOrEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-4%5BModel%5D)