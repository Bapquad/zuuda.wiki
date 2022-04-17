### Methods
#### `LikeOn`
[non-static] Makes the query with `LIKE` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->likeOn('name', "%ppl%");
```
**Example 02**
```php
$model->likeOn(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$model->likeOn(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$model->likeOn(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `NotOn`
[non-static] Makes the query with `NOT` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notOn('id', 1234);
```
**Example 02**
```php
$model->notOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotBetweenOn`
[non-static] Makes the query with `NOT BETWEEN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notBetweenOn('id', array(1230, 1234));
```
**Example 02**
```php
$model->notBetweenOn(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
***
#### `NotEqualOn`
[non-static] Makes the query with not equal on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notEqualOn('id', 1234);
```
**Example 02**
```php
$model->notEqualOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notEqualOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notEqualOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotInOn`
[non-static] Makes the query with `NOT IN` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notInOn('id', array(1230, 1231, 1232, 1233, 1234));
```
**Example 02**
```php
$model->notInOn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$model->notInOn(array(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `NotLikeOn`
[non-static] Makes the query with `NOT LIKE` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notLikeOn('id', 1234);
```
**Example 02**
```php
$model->notLikeOn(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$model->notLikeOn(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$model->notLikeOn(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotNullOn`
[non-static] Makes the query with `NOT NULL` on.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$model->notNullOn('id');
```
**Example 02**
```php
$model->notNullOn('id', 'name');
```
**Example 03**
```php
$model->notNullOn(array('id', 'name'));
```
***
#### `OrBetween`
[non-static] Makes the query with `OR BETWEEN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orBetween('id', array(1230, 1234));
```
**Example 02**
```php
$this->model->orBetween(array(
  array('id' => array(1230, 1234))
  array('user' => array(3210, 3214))
));
```
***
#### `OrWhere`
[non-static] Makes the query with `OR` where.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orWhere('id', '===', 1234);
```
**Example 02**
```php
$this->model->orWhere('id', '==', 1234);
```
**Example 03**
```php
$this->model->orWhere('id', '=', 1234);
```
**Example 04**
```php
$this->model->orWhere('id', 1234);
```
**Example 05**
```php
$this->orWhere('id', '!=', 1234);
```
**Example 06**
```php
$this->model->orWhere('id', '>', 1234);
```
**Example 07**
```php
$this->model->orWhere('id', '>=', 1234);
```
**Example 08**
```php
$this->model->orWhere('id', '<', 1234);
```
**Example 09**
```php
$this->model->orWhere('id', '<=', 1234);
```
**Example 10**
```php
$this->model->orWhere('id', 'between', 1230, 1234);
```
**Example 11**
```php
$this->model->orWhere('id', 'equal', 1234);
```
**Example 12**
```php
$this->model->orWhere('id', 'greater than', 1234);
```
**Example 13**
```php
$this->model->orWhere('id', 'greater than or equal', 1234);
```
**Example 14**
```php
$this->model->orWhere('id', 'is', 1234);
```
**Example 15**
```php
$this->model->orWhere('id', 'in', 1230, 1231, 1232, 1233, 1234);
```
**Example 16**
```php
$this->model->orWhere('name', 'in', array("apple", "banana", "coconut"));
```
**Example 17**
```php
$this->model->orWhere('id', 'is not', 1234);
```
**Example 18**
```php
$this->model->orWhere('id', 'is not', NULL);
```
**Example 19**
```php
$this->model->orWhere('id', 'less than', 1234);
```
**Example 20**
```php
$this->model->orWhere('id', 'less than or equal', 1234);
```
**Example 21**
```php
$this->model->orWhere('name', 'like', "%ppl%");
```
**Example 22**
```php
$this->model->orWhere('id', 'not', 1234);
```
**Example 23**
```php
$this->model->orWhere('id', 'not', NULL);
```
**Example 24**
```php
$this->model->orWhere('id', 'not equal', 1234);
```
**Example 25**
```php
$this->model->orWhere('id', 'not in', 1230, 1231, 1232, 1233);
```
**Example 26**
```php
$this->model->orWhere('name', 'not in', array("apple", "banana", "coconut"));
```
**Example 27**
```php
$this->model->orWhere('id', 'not like', "%ppl%");
```
**Example 28**
```php
$this->model->orWhere(array(
  array('id', 'between', array(1230, 1234)), 
  array('title', 'like', "%ppl%")
));
```
***
#### `OrEqual`
[non-static] Makes the query with `OR` equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orEqual('id', 1234);
```
**Example 02**
```php
$this->model->orEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrGreater`
[non-static] Makes the query with `OR` greater.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreater('id', 1234);
```
**Example 02**
```php
$this->model->orGreater(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreater(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreater(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrGreaterThan`
[non-static] Makes the query with `OR` greater than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThan('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThan(array(
  array('id', 1234), 
  array('item' => 123456789)
));
```
***
#### `OrGreaterThanOrEqual`
[non-static] Makes the query with `OR` greater than or equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIn`
[non-static] Makes the query with `OR IN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->orIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->orIn(array(
  array('id'   => array(1230, 1231, 1232, 1233)), 
  array('name' => array("apple", "banana", "coconut"))
));
```
***
#### `OrIs`
[non-static] Makes the query with `OR IS`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->oris('is', 1234);
```
**Example 02**
```php
$this->model->oris(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->oris(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->oris(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIsNot`
[non-static] Makes the query with `OR IS NOT`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNot('id', 1234);
```
**Example 02**
```php
$this->model->orIsNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orIsNot(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orIsNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrIsNotNull`
[non-static] Makes the query with `OR IS NOT NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotNull('id');
```
**Example 02**
```php
$this->model->orIsNotNull('id', 'name');
```
**Example 03**
```php
$this->model->orIsNotNull(array('id', 'name'));
```
***
#### `OrIsNull`
[non-static] Makes the query with `OR IS NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNull('id');
```
**Example 02**
```php
$this->model->orIsNull('id', 'title');
```
**Example 03**
```php
$this->model->orIsNull(array('id', 'title'));
```
***
#### `OrLess`
[non-static] Makes the query with `OR` less than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orless('id', 1234);
```
**Example 02**
```php
$this->model->orless(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orless(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orless(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLessThan`
[non-static] Makes the query with `OR` less than.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThan('id', 1234);
```
**Example 02**
```php
$this->model->orLessThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orLessThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orLessThan(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLessThanOrEqual`
[non-static] Makes the query with `OR` less than or equal.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanOrEqual('id', 1234)
```
**Example 02**
```php
$this->model->orLessThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orLessThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orLessThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrLike`
[non-static] Makes the query with the `OR LIKE`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLike('name', "%ppl%");
```
**Example 02**
```php
$this->model->orLike(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$this->model->orLike(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$this->model->orLike(array(
  array('name' => "%ppl%"), 
  array('title', "%ple%")
));
```
***
#### `OrNot`
[non-static] Makes the query with `OR NOT`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instanece.

**Example 01**
```php
$this->model->orNot('id', 1234);
```
**Example 02**
```php
$this->model->orNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orNot(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrNotBetween`
[non-static] Makes the query with `OR NOT BETWEEN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotBetween('id', array(1230, 1234));
```
**Example 02**
```php
$this->model->orNotBetween(array(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
***
#### `OrNotEqual`
[non-static] Makes the query with `OR NOT EQUAL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotEqual('id', 1234);
```
**Example 02**
```php
$this->model->orNotEqual(
  array('id', 1234), 
  array('time' => 123456)
);
```
**Example 03**
```php
$this->model->orNotEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orNotEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrNotIn`
[non-static] Makes the query with `OR NOT IN`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->orNotIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->isNotIn(array(
  array('id'   => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `OrNotLike`
[non-static] Makes the query with `OR NOT LIKE`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotLike('name', "%ppl%");
```
**Example 02**
```php
$this->model->orNotLike(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
);
```
**Example 03**
```php
$this->model->orNotLike(array(
  'name' => "%ppl%", 
  'title' => "%ple%", 
));
```
**Example 04**
```php
$this->model->orNotLike(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `OrNotNull`
[non-static] Makes the query with `OR NOT NULL`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotNull('id');
```
**Example 02**
```php
$this->model->orNotNull('id', 'name');
```
**Example 03**
```php
$this->model->orNotNull(array('id', 'name'));
```
***
#### `OrWhereAnd`
[non-static] Makes the query with `OR WHERE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orWhereAnd(array(
  'id'        => 1234, 
  'time'      => 123456789, 
  'published' => 1
));
```
**Example 02**
```php
$this->model->orWhereAnd(array(
  array('id', 1234), 
  array('time' => 123456789), 
  array('user', 3214)
));
```
**Example 03**
```php
$this->model->orWhereAnd(array(
  array('id', '=', 1234), 
  array('user', '=', 3214), 
  array('name', 'like', "%ppl%")
));
```
**Example 04**
```php
$this->model->orWhereAnd(
  array('id', '=', 1234), 
  array('user', '=', 3214), 
  array('time', '>', 123456789)
);
```
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-5%5BModel%5D)