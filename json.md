JSON
=====
JSON (JavaScript Object Notation) est un format de données textuelles, générique, dérivé de la notation des objets du langage JavaScript.

##Links
http://www.w3schools.com/json/  

##Start with JSON

**First example**
```js
{"employees":[
    {"firstName":"John", "lastName":"Doe"},
    {"firstName":"Anna", "lastName":"Smith"},
    {"firstName":"Peter", "lastName":"Jones"}
]}
```  
Names in JSON requires **double quotes**.

Since JSON uses JavaScript syntax, it uses standard JS functions to convert JSON data into native objects.

```var obj = JSON.parse(monTexteJSON)``` : transforme le texte JSON en objet javascript.

