> *Zuuda Framework provide you some great tools for config security for your application.*

You can read more about security in Zuuda PHP Framework.
* [**Authentication**](https://github.com/Bapquad/zuuda/wiki/Authentication)
* [**Hash**](https://github.com/Bapquad/zuuda/wiki/Hash)

### SQL Injection
Zuuda Framework automaticaly use magic quote method, when user input have any quote mark, it converted to escaped string before stored into Database, that helps you avoid from problems about SQL injection in SQL servers.

### Authentication
Zuuda Framework provide multiple methods support make an authentication for web application. Typically, the quickly way is used `Auth` class, The authentication make a session variable stored validated user information. If user information is empty, the method `Auth::id()` return the `NULL` value.

### Hashing
Hash in Zuuda Framework is config with `ENCRYPT` directory in the *./config.php*, while the value of request key is present for hashing method for data in `Request` class, the value of query key is present for hashing method for data in `Query` class.