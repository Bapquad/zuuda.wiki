### Methods
#### `Equal`
[non-static] Make a equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->equal('id', 1234);
```
**Example 02**
```php
$this->model->equal(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 03**
```php
$this->model->equal(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 04**
```php
$this->model->where(array(
  array('id', 1234), 
  array('name' => "apple")
));
```
***
#### `__()`
[non-static] Make the equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->__(1234);
```
**Example 02**
```php
$this->model->__('id', 1234);
```
**Example 03**
```php
$this->model->__(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 04**
```php
$this->model->__(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 05**
```php
$this->model->__(array(
  array('id', 1234), 
  array('name', "Apple")
));
```
***
#### `Eq`
[non-static] Making the equality query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01: Using default primary key.**
```php
$this->model->eq(1234);
```
**Example 02**
```php
$this->model->eq('id', 1234);
```
**Example 03**
```php
$this->model->eq(array(
  'id' => 1234, 
  'name' => "apple"
));
```
**Example 04**
```php
$this->model->eq(
  array('id', 1234), 
  array('name' => "apple")
);
```
**Example 05**
```php
$this->model->eq(array(
  array('id', 1234), 
  array('name' => "apple")
));
```
***
#### `Greater`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greater('id', 1234);
```
**Example 02**
```php
$this->model->greater(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greater(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greater(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Gt`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->gt('id', 1234);
```
**Example 02**
```php
$this->model->gt(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$this->model->gt(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$this->model->gt(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThan`
[non-static] Makes the greater than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThan('id', 1234);
```
**Example 02**
```php
$this->model->greaterThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greaterThan(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greaterThan(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `GreaterThanOrEqual`
[non-static] Make the greater than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->greaterThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->greaterThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->greaterThanOrEqual(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->greaterThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Gteq`
[non-static] Makes the greater than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->gteq('id', 1234);
```
**Example 02**
```php
$this->model->gteq(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 03**
```php
$this->model->gteq(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 04**
```php
$this->model->gteq(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `In`
[non-static] Makes the `IN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->in('id', array(1230, 1231, 1232, 1233, 1234));
```
**Example 02**
```php
$this->model->in('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->in(
  'id'   => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214, 3215)
);
```
***
#### `Is`
[non-static] Makes the `IS` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->is('id', 1234);
```
**Example 02**
```php
$this->model->is(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->is(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->is(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNot`
[non-static] Makes the `ISNOT` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNot('id', 1234);
```
**Example 02**
```php
$this->model->isNot(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->isNot(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->isNot(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `IsNotNull`
[non-static] Makes the `ISNOT NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNotNull('id');
```
**Example 02**
```php
$this->model->isNotNull('id', 'name');
```
**Example 03**
```php
$this->model->isNotNull(array('id', 'name'));
```
***
#### `IsNull`
[non-static] Makes the `IS NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->isNull('id');
```
**Example 02**
```php
$this->model->isNull('id', 'name');
```
**Example 03**
```php
$this->model->isNull(array('id', 'name'));
```
***
#### `Less`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instasnce.

**Example 01**
```php
$this->model->less('id', 1234);
```
**Example 02**
```php
$this->model->less(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->less(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->less(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThan`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model  instance.

**Example 01**
```php
$this->model->lessThan('id', 1234);
```
**Example 02**
```php
$this->model->lessThan(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lessThan(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->lessThan(array(
  array('id', 1234), 
  array('item' => 123456789)
));
```
***
#### `Lt`
[non-static] Makes the less than query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lt('id', 1234);
```
**Example 02**
```php
$this->model->lt(
  array('id', 1234), 
  array('item' => 123456789)
);
```
**Example 03**
```php
$this->model->lt(array(
  'id'   => 1234, 
  'item' => 123456789
));
```
**Example 04**
```php
$this->model->lt(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `LessThanOrEqual`
[non-static] Makes the less than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lessThanOrEqual('id', 1234);
```
**Example 02**
```php
$this->model->lessThanOrEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lessThanOrEqual(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->lessThanOrEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Lteq`
[non-static] Makes the less than or equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->lteq('id', 1234);
```
**Example 02**
```php
$this->model->lteq(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->lteq(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example0 04**
```php
$this->model->lteq(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Like`
[non-static] Makes the `LIKE` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->like('name', "%ppl%");
```
**Example 02**
```php
$this->model->like(
  array('name', "%ppl%"), 
  array('title' => "%ple")
);
```
**Example 03**
```php
$this->model->like(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 04**
```php
$this->model->like(array(
  array('name', "%ppl%"), 
  array('title' => "%ple%")
));
```
***
#### `Not`
[non-static] Makes the `NOT` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->not('id', 1234);
```
**Example 02**
```php
$this->model->not(
  'id' => 1234, 
  'time' => 123456789
);
```
**Example 03**
```php
$this->model->not(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->not(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotBetween`
[non-static] Makes the `NOT BETWEEN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notBetween(
  'request_time', 
  array('2019-05-01 00:00:00', '2019-06-01 00:00:00')
);
```
**Example 02**
```php
$this->model->notBetween(array(
  array('request_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00')), 
  array('changed_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00')),
  array('created_time', array('2019-05-01 00:00:00', '2019-06-01 00:00:00'))
));
```
***
#### `Diff`
[non-static] Makes the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->diff('id', 1234);
```
**Example 02**
```php
$this->model->diff(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->diff(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->diff(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotEqual`
[non-static] Make the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notEqual('id', 1234);
```
**Example 02**
```php
$this->model->notEqual(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->notEqual(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->notEqual(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotIn`
[non-static] Makes the `NOT IN` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notIn('id', array(1230, 1231, 1232, 1233));
```
**Example 02**
```php
$this->model->notIn('id', 1230, 1231, 1232, 1233, 1234);
```
**Example 03**
```php
$this->model->notIn(array(
  array('id'   => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
));
```
***
#### `NotLike`
[non-static] Makes the `NOT LIKE` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notLike('id', 1234);
```
**Example 02**
```php
$this->model->notLike(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->notLike(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->notLike(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `Ne`
[non-static] Makes the not equal query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->ne('id', 1234);
```
**Example 02**
```php
$this->model->ne(
  array('id', 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->ne(array(
  'id'   => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->ne(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `NotNull`
[non-static] Makes the `NOT NULL` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->notNull('id');
```
**Example 02**
```php
$this->model->notNull('id', 'name');
```
**Example 03**
```php
$this->model->notNull(array('id', 'time'));
```
***
#### `WhereOr`
[non-static] Makes the `WHERE OR` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->whereOr(array(
  'id' => 1234, 
  'name' => "John Paul", 
  'user' => 3214
));
```
**Example 02**
```php
$this->model->whereOr(array(
  array('id' => 1234), 
  array('name' => "John Paul"), 
  array('user' => 3214)
));
```
**Example 03**
```php
$this->model->whereOr(array(
  array('id', 1234), 
  array('name', "John Paul"), 
  array('user', 3214)
));
```
**Example 04**
```php
$this->model->whereOr(array(
  array('id', '==', 1234), 
  array('name', '==', "John Paul"), 
  array('time', '!=', 123456789)
));
```
**Example 05**
```php
$this->model->whereOr(
  array('id', '==', 1234), 
  array('name', '==', "John Paul"), 
  array('time', '!=', 123456789)
);
```
***
#### `BetweenOr`
[non-static] Makes the `BETWEEN OR` query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->betweenOr(array(
  array('id'   => array(1230, 1234)), 
  array('user' => array(3210, 3214)),
));
```
**Example 02**
```php
$this->model->betweenOr(
  array('id'   => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
***
#### `EqualOr`
[non-static] Makes the equal or query.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->equalOr(array(
  'id'   => 1234, 
  'name' => "John Paul"
));
```
**Example 02**
```php
$this->model->equalOr(
  array('id'   => 1234), 
  array('name' => "John Paul")
);
```
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-3%5BModel%5D)