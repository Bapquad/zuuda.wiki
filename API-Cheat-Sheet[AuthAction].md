> *Used to make the authentication for sub applications.*

**Parameter**
* Has no parameter.

***
### Methods
#### `Deny`
[static] Deny the authentication access to current application.

**Parameter**
* Has no parameter.

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction; 

authaction::instance('soccer')->deny();
```
***
#### `Goto`
[static] Direct the authentication on current application to URL.

**Parameter**
* `$url:string` - The URL will direct to. Required

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance('soccer')->goto('/se');
```
***
#### `Back`
[static] Back the previous step of history if the authentication is in the current application.

**Parameter**
* Has no parameter.

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance('soccer')->back();
```
***
#### `Home`
[static] Redirect the authentication to base page of the application.

**Parameter**
* Has no parameter.

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction; 

authaction::instance('soccer')->home();
```
***
#### `Head`
[static] Direct the authentication to the URL.

**Parameter**
* `$url:string` - The URL string is directed. Required

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance('soccer')->head('/se');
```
***
#### `Stay`
[static] Hold the authentication on the current application.

**Parameter**
* Has no parameter.

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance('soccer')->stay();
```
***
#### `Only`
[static] Hold the authentication on the current application.

**Parameter**
* Has no parameter.

**Return**

Returns the `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance('soccer')->only();
```
***
#### `Sign`
[static] Sign (in|out|up) the account for the authentication of current application.

**Parameters**
* `$sign:string` - The sign of the action (signin, signout, signup). Required
* `$param:string` - The param of the action. Optional

**Return**

Returns the `NULL` value.

**Example 01: Signin an account**
```php
use Zuuda\AuthAction as Auth;

auth::sign('-in', '$username=john$password=342');
```
**Example 02: Signout an account**
```php
use Zuuda\AuthAction as Auth;

auth::sign('-out');
```
**Example 03: Signup an account**
```php
use Zuuda\AuthAction as Auth;

auth::sign('-up', '$user=john;$pwd=abc;$mail=john@example.com');
```
***
#### `Instance`
[static] Instance a singleton `AuthAction` object.

**Parameter**
* Has no parameter.

**Return**

Returns the singleton `AuthAction` instance.

**Example**
```php
use Zuuda\AuthAction;

authaction::instance();
```