> *API References of Zuuda Framework - A Place for learning more about Zuuda API.*
### Constants
Contains two typical constants
#### `WEB_DIR`
Hold the absolute path of web directory in file system.

**Example**
```php
$tmp_path = WEB_DIR."tmp";
```
***
#### `WEB_PATH`
Hold the base path of the website in http URL.

**Example**
```php
$url = WEB_PATH."/fav.ico"
```
***
### Functions
Contains general functions of `zuuda`.
* [**`base`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#base) - Used to return the base url of the path.
* [**`asset`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#asset) - Return the absolute path of the relative asset path.
* [**`back`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#back) - Back to the previous step of history.
* [**`abort`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#abort) - Abort a page process and display error page.
* [**`direct`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#direct) - Direct to the specify page.
* [**`move`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#move) - Move the file from old path to new path.
* [**`report`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#report) - Write or append the report content.
* [**`padnum`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#padnum) - Padding the zero character before the number.
* [**`encrypt`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#encrypt) - Encrypting the string to encrypted string.
* [**`decrypt`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#decrypt) - Decrypting the encrypted string to normal string.
* [**`ndefine`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D#ndefine) - Define a constant. If the constant had existed, it is abort.

You can learn more about them at [API Cheat Sheet[Functions]](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFunctions%5D).
***
### Namespaces
Namespace `zuuda` contains following classes.
* [**`App`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BApp%5D) - Used to run an appware developed by third party.
* [**`Application`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BApplication%5D) - Application used to organize drivers and services in an application.
* [**`Auth`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BAuth%5D) - Setup and retrieve user authentication data.
* [**`AuthAction`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BAuthAction%5D) - Used to make the authentication for sub applications.
* [**`Block`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BBlock%5D) - The block code of the widgets.
* [**`Cache`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BCache%5D) - Handle the cache of the application.
* [**`cFile`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BcFile%5D) - Handle the file system of the application.
* [**`Comsite`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BComsite%5D) - Handle the boardcast of the application.
* [**`Config`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BConfig%5D) - Handle the application's configurations.
* [**`Controller`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BController%5D) - Handle the actions of the application.
* [**`Cookie`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BCookie%5D) - Handle the application's cookie.
* [**`Error`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BError%5D) - Handle the application's errors.
* [**`FileInfo`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFileInfo%5D) - Handle the information of the files.
* [**`FileLoader`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFileLoader%5D) - Handle the loader of the files.
* [**`FileUploader`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFileUploader%5D) - Handle the upload files.
* [**`Flash`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BFlash%5D) - An utility allows make the flash message.
* [**`Html`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BHtml%5D) - Handle the view's output.
* [**`Model`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet-1%5BModel%5D) - Handle the data-source.
* [**`Pop`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BPop%5D) - An utility make output with the script.
* [**`Query`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BQuery%5D) - Handle the query data.
* [**`Request`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BRequest%5D) - Handle the request data.
* [**`Response`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BResponse%5D) - Handle the application's response.
* [**`Route`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BRoute%5D) - Handle the routing of the application.
* [**`Section`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BSection%5D) - Handle the blocks of the application.
* [**`Session`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BSession%5D) - Handle the application's session.
* [**`Text`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BText%5D) - An utility for processing the text.
* [**`VarDoc`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BVarDoc%5D) - An utility for output the document with the dynamic variables.
* [**`View`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BView%5D) - Handle the application's view.
* [**`ZipReader`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BZipReader%5D) - An utility for reading the zip files.
* [**`Zipper`**](https://github.com/Bapquad/zuuda/wiki/API-Cheat-Sheet%5BZipper%5D) - An utility for processing the zip files.
