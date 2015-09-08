npm
====

npm is a Node package manager. It is originally used for the server side. It is a website that references all server-side packages.



##Commands

``` npm install mypackage --global ``` : installs mypackage globally.  

``` npm install mypackage ``` : creates a node_modules folder and installs mypackage into it.

``` uglifyjs example.js -o example.min.js ``` : minify example.js into example.min.js
 
``` uglifyjs example.js -o example.min.js ``` : 

``` npm list --global ``` : lists your packages globally installed.

``` npm uninstall underscore ``` : uninstall locally underscore.

``` npm install underscore@1.7.0 ``` : installs version 1.7.0 of underscore.

``` npm update mypackage ``` : updates mypackage.


 ##Use

``` npm init ``` : is gonna ask you some questions. You should answer to them to initialize npm in your repo. It creates a package.json for your app.

Each package that you install has a description of its content. You can find this description in its package.json.  

When installing locally a package for your app, you should always run : 
```bash
 npm install mypackage --save
```
This installs the package and adds it in "dependencies" in your app's package.json, . Running ``` npm install ```  will install all packages listed in your app's package.json.  
If you run ``` npm install mypackage --save --dev ``` , it will install mypackage and add it in "devDependencies" in your app's package.json.

####Properties of package.json
The .js file that is the running entry point is stored as a string in the "main" property of package.json.

The "test" property is a script executed with ``` npm test ```. For example, we can put here the path to a gulp file that will test whatever we want to be tested in our app.

We can also add other properties in the package.json like : ``` "myprop" : "dosomething" ``` and run it through bash command : ``` npm run myprop ``` 

The package are listed with their version, as in this "dependencies" : 
```
"dependencies": {
    "angular": "^1.3.16",
    "angular-animate": "^1.3.16",
    "angular-mocks": "^1.3.16",
    "ionic-sdk": "^1.0.0"
  }
```
for "angular-animate", the '^' before the version reference says that the last version of 1.3.x will be installed if missing.



