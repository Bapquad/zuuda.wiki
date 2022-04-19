> *Zuuda provide you the classes for making an authentication by storing and checking the user information that you retrieved from validating your login form.*

### Define the authentication
After validating your login form with username and password. Let's get the validated user information and store it into session variable. You can do that like as following example.
```php
use Zuuda\Auth;
use Models\UserModel;
...
route::post('/login', function($req, $res) 
{
  $user = new UserModel;
  $user_info = $user->eq('mail', $mail)->first();
  auth::make($user_info);
});
```
Make sure the `$user_info` stored the data like as following format
```php
$user_info = array(
  '_id' => '1', 
  'name' => 'John Paul', 
  'mail' => 'john@example.com'
)
```
### Check the authentication
And in any scope of your project, you can access to that information easily like as following example
```php
use Zuuda\Auth;

route::get('/member', function($req, $res) 
{
  if(auth::has('_id')) 
  {
    $userId = auth::_id();
    $username = auth::name();
    $usermail = auth::mail(); 
  }
});
```