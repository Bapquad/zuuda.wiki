### Methods
#### `OrBetweenAnd`
[non-static] Makes the query with `OR BETWEEN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orBetweenAnd(array(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
));
```
**Example 02**
```php
$this->model->orBetweenAnd(
  array('id'   => array(1230, 1234)), 
  array('time' => array(123456780, 123456789))
);
```
***
#### `OrEqualAnd`
[non-static] Makes the query with `OR` equal `AND`.

**Parameter**
* `...:list` - [non-static] Makes the query with OR equal AND.

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrGreaterAnd`
[non-static] Makes the query with `OR` greater `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orGreaterAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrGreaterThanAnd`
[non-static] Makes the query with `OR` greater than `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orGreaterThanAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrGreaterThanOrEqualAnd`
[non-static] Makes the query with or greater than or equal and.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orGreaterThanOrEqualAnd('id', 1234);
```
**Example 02**
```php
$this->model->orGreaterThanOrEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 03**
```php
$this->model->orGreaterThanOrEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 04**
```php
$this->model->orGreaterThanOrEqualAnd(array(
  array('id', 1234), 
  array('time' => 123456789)
));
```
***
#### `OrInAnd`
[non-static] Makes the query with `OR IN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orInAnd(array(
  'id' => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
**Example 02**
```php
$this->model->orInAnd(
  array('id' => array(1230, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213))
);
```
***
#### `OrIsAnd`
[non-static] Makes the query with `OR IS AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orInAnd(array(
  'id' => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
**Example 02**
```php
$this->model->orInAnd(
  array('id' => array(1230, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213))
);
```
***
#### `OrIsNotAnd`
[non-static] Makes the query with `OR IS NOT AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orIsNotAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrIsNotNullAnd`
[non-static] Makes the query with `OR IS NOT NULL AND`.

**Parameter**
* `...:list` - The list of fields, Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNotNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orIsNotNullAnd(array('id', 'name'));
```
***
#### `OrIsNullAnd`
[non-static] Makes the query with `OR IS NULL AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orIsNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orIsNullAnd(array('id', 'name'));
```
***
#### `OrLessAnd`
[non-static] Makes the query with `OR LESS AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orLessAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrLessThanAnd`
[non-static] Makes the query with `OR LESS THAN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanAnd(
  array('id' => 1234), 
  array('time' => 123456789) 
);
```
**Example 02**
```php
$this->model->orLessThanAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrLessThanOrEqualAnd`
[non-static] Makes the query with `OR LESS THAN OR` equal `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLessThanOrEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orLessThanOrEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrLikeAnd`
[non-static] Makes the query with `OR LIKE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orLikeAnd(array(
  'name' => "%ppl%", 
  'title' => "%ple%"
));
```
**Example 02**
```php
$this->model->orLikeAnd(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
***
#### `OrNotAnd`
[non-static] Makes the query with `OR NOT AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
**Example 02**
```php
$this->model->orNotAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
***
#### `OrNotBetweenAnd`
[non-static] Makes the query with `OR NOT BETWEEN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotBetweenAnd(array(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
));
```
**Example 02**
```php
$this->model->orNotBetweenAnd(
  array('id' => array(1230, 1234)), 
  array('user' => array(3210, 3214))
);
```
***
#### `OrNotEqualAnd`
[non-static] Makes the query with `OR NOT` equal `AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotEqualAnd(array(
  'id' => 1234, 
  'time' => 123456789
));
```
**Example 02**
```php
$this->model->orNotEqualAnd(
  array('id' => 1234), 
  array('time' => 123456789)
);
```
***
#### `OrNotInAnd`
[non-static] Makes the query with `OR NOT IN AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotInAnd(
  array('id' => array(1230, 1231, 1232, 1233, 1234)), 
  array('user' => array(3210, 3211, 3212, 3213, 3214))
);
```
**Example 02**
```php
$this->model->orNotInAnd(array(
  'id'   => array(1230, 1231, 1232, 1233, 1234), 
  'user' => array(3210, 3211, 3212, 3213, 3214)
));
```
***
#### `OrNotLikeAnd`
[non-static] Makes the query with `OR NOT LIKE AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotLikeAnd(array(
  'name' => "%ppl%", 
  'title' => "%ple%" 
));
```
**Example 02**
```php
$this->model->orNotLikeAnd(
  array('name' => "%ppl%"), 
  array('title' => "%ple%")
);
```
***
#### `OrNotNullAnd`
[non-static] Makes the query with `OR NOT NULL AND`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orNotNullAnd('id', 'name');
```
**Example 02**
```php
$this->model->orNotNullAnd(array('id', 'name'));
```
***
#### `GroupBy`
[non-static] Makes the query with `GROUP BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->groupBy('cate_id');
```
**Example 02**
```php
$this->model->groupBy('count(cate_id)');
```
**Example 03**
```php
$this->model->groupBy('cate_id', 'name');
```
**Example 04**
```php
$this->model->groupBy('count(cate_id)', 'count(name)');
```
**Example 05**
```php
$this->model->groupBy(array('cate_id', 'name'));
```
**Example 06**
```php
$this->model->groupBy(array(
  'count(cate_id)', 
  'count(name)'
));
```
**Example 07**
```php
$this->model->groupBy(
  array('cate_id'), 
  array('name')
);
```
**Example 08**
```php
$this->model->groupBy(
  array('count(cate_id)'), 
  array('count(name)')
);
```
***
#### `Order`
[non-static] Makes the query with `ORDER`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->order('name');
```
**Example 02: Reverse the order.**
```php
$this->model->order('name', 'desc');
```
**Example 03**
```php
$this->model->order(
  array('id', 'desc'), 
  array('name', 'asc')
);
```
**Example 04**
```php
$this->model->order('count(name)', 'desc');
```
**Example 05**
```php
$this->model->order(
  array('count(id)', 'desc'), 
  array('count(name)', 'asc')
);
```
***
#### `OrderBy`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->orderBy('name');
```
**Example 02: Reverse the sorting**
```php
$this->model->orderBy('name', 'desc');
```
**Example 03**
```php
$this->model->orderBy(
  array('id', 'desc'), 
  array('name', 'asc')
);
```
**Example 04**
```php
$this->model->orderBy('count(name)', 'desc');
```
**Example 05**
```php
$this->model->orderBy(
  array('count(id)', 'desc'), 
  array('count(name)', 'asc')
);
```
***
#### `Sort`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->sort('name');
```
**Example 02: Reverse the sorting**
```php
$this->model->sort('name', 'desc');
```
**Example 03**
```php
$this->model->sort(
  array('id', 'desc'), 
  array('name', 'asc') 
);
```
**Example 04**
```php
$this->model->sort('count(name)', 'desc');
```
**Example 05**
```php
$this->model->sort(
  array('count(name)', 'asc'), 
  array('count(id)', 'desc')
);
```
***
#### `SortBy`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `...:list` - The list of fields. Required

**Return**

Returns the model instance.

**Example 01**
```php
$this->model->sortBy('name'); 
```
**Example 02: Reverse the sorting**
```php
$this->model->sortBy('name', 'desc');
```
**Example 03**
```php
$this->model->sortBy(
  array('name', 'asc'), 
  array('id', 'desc')
);
```
**Example 04**
```php
$this->model->sortBy('count(name)', 'desc');
```
**Example 05**
```php
$this->model->sortBy(
  array('count(name)', 'asc'), 
  array('count(id)', 'desc')
);
```
***
#### `OrderDesc`
[non-static] Makes the query with `ORDER BY DESC`.

**Parameter**
* `$field:string` - The fields want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->orderDesc('id');
```
***
#### `OrderAsc`
[non-static] Makes the query with `ORDER BY ASC`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->orderAsc('id');
```
***
#### `SortAsc`
[non-static] Makes the query with `ORDER BY`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->sortAsc('id');
```
***
#### `SortDesc`
[non-static] Makes the query with `ORDER BY DESC`.

**Parameter**
* `$field:string` - The field want to sort. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->sortDesc('id');
```
***
#### `Limit`
[non-static] Makes the query with `LIMIT`.

**Parameter**
* `$limit:number` - The limit of number of selected records. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->limit(1000);
```
***
#### `Offset`
[non-static] Makes the query with `OFFSET`.

**Parameter**
* `$skip:number` - The number of skipped steps. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->offset(100);
```
***
#### `Seek`
[non-static] Makes the query with `OFFSET`.

**Parameter**
* `$skip:number` - The number of skipped steps. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->seek(100);
```
***
#### `SetPage`
[non-static] Set the current page for the query.

**Parameter**
* `$page:name` - The number of page want to query. Required

**Return**

Returns the model instance.

**Example**
```php
$this->model->setPage(11);
```
***
#### `Page`
[non-static] Set the current page for the query.

**Parameter**
* `$page:number` - The current page. Required

**Return**

Returns the model  instance.

**Example**
```php
$this->model->page(11);
```
***
#### `View`
[non-static] Query the VIEW.

**Parameter**
* `$view_name:string` - The name of the view. Required

**Return**

Returns the result array of VIEW query.

**Example**
```php
$users = $this->model->view('user_list');
```
***
#### `Call`
[non-static] Call the proceduce name.

**Parameter**
* `$proc_name:string` - The name of proceduce. Required
* `...:list` - The in or out variable name. Optional

**Return**

Returns the result of proceduce calling.

**Example 01**
```php
$this->model->call('proc_name', 'in', '&out');
```
**Example 02**
```php
$this->model->call('proc_name', '&out', 'in');
```
**Example 03**
```php
$this->model->call('proc_name', '&out1', '&out2', 'in');
```
***
#### `Proc`
[non-static] Call the proceduce.

**Parameter**
* `$proc_name:string` - The proceduce name. Required
* `...:list` - The in or out variable name. Optional

**Return**

Returns the result array of proceduce calling.

**Example 01**
```php
$this->model->proc('proc_name', 'in', '&out');
```
**Example 02**
```php
$this->model->proc('proc_name', '&out', 'in');
```
**Example 03**
```php
$this->model->proc('proc_name', '&out1', '&out2', 'in');
```
***
#### `Func`
[non-static] Execute the function.

**Parameter**
* `$func_name:string` - The name of function. Required
* `...:list` - The list of params. Optional

**Return**

Returns the result of executing.

**Example**
```php
$this->model->func('greet', "Hello world");
```
***
#### `Transaction`
[non-static] Start the transaction.

**Parameter**
* $name:any - The string name or the transaction function. Optional

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->save($data);
  $model->commit();
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    ...
    $model->save($data);
    $model->commit();
  });
}
```
**Example 03**
```php
function IndexAction() 
{
  $model->transaction('start');
  $model->save($data);
  $model->transaction('commit');
}
```
***
#### `Commit`
[non-static] Commit the transaction.

**Parameter**
* Has no parameter.

**Return**

Returns the model instance.

**Example 01**
```php
function IndexAction() 
{
  $model->transaction();
  $model->save($data);
  $model->commit();
}
```
**Example 02**
```php
function IndexAction() 
{
  $model->transaction(function($model) 
  {
    $model->save($data);
    $model->commit();
  });
}
```
**Example 03**
```php
function IndexAction() 
{
  $model->transaction('start');
  $model->save($data); 
  $model->transaction('commit');
}
```
[Read More](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-6%5BModel%5D)