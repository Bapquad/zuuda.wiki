> *In this content show you how to create a Php project with Zuuda PHP framework. You can create project with github source, composer require command or composer create project.*

### Create project with Github
You can access the following url for the source on github: https://github.com/bapquad/zuuda-create-project.git

Next, you can download this source or clone this git-source to local computer into the folder where you want create project to.

Finally, In the same folder level of the project you can run this following command in your terminal window.
```
composer update
```
Now, waiting for the composer update vendor's requirements.
### Create project with require command
First you creates the project folder, example blog folder. Next inside this folder, let's type the following command line into your terminal window.
```
composer require bapquad/zuuda
```
With this method of create project you should see the guide about directory structure.
### Create project with create-project command
For creating project with create-project command of the composer, let's type the following command into your terminal window.
```
composer create-project --prefer-dist bapquad/zuuda-create-project blog <version>
```
You can replace `<version>` to the specular version, such as `1.0.x`

With above command, it would created a source folder named blog, and inside this folder contains the folder structure of the project.

Finally, waiting for the composer install the new project completely.