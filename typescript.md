Typescript
=========

TypeScript est un langage de programmation libre et open-source développé par Microsoft qui a pour but de simplifier la création d'applications web. C'est un sur-ensemble de JavaScript: tout code JavaScript correct peut être utilisé avec TypeScript.

##Links
[Documentation](https://www.typescriptlang.org/docs/tutorial.html) 

##Basics
You can use the js syntax in .ts files.  
To compile myFile.ts file into a myFile.js file, type in console ```tsc myFile.ts```   

####Type
You can add a type to variables. If a type does not match in the code, an error will appear when trying to compile into .js   
```
function greeter(person: string) {
    return "Hello, " + person;
}
```

####Interface and Class
```
class Student {
    fullName: string;
    constructor(public firstName, public middleInitial, public lastName) {
        this.fullName = firstName + " " + middleInitial + " " + lastName;
    }
}

interface Person {
    firstName: string;
    lastName: string;
}

function greeter(person : Person) {
    return "Hello, " + person.firstName + " " + person.lastName;
}

var user = new Student("Jane", "M.", "User");
```

Inheritance:
```
class Animal {
    name: string;
    constructor(theName: string) { this.name = theName; }
    move(distanceInMeters: number = 0) {
        console.log(`${this.name} moved ${distanceInMeters}m.`);
    }
}

class Snake extends Animal {
    constructor(name: string) { super(name); }
    move(distanceInMeters = 5) {
        console.log("Slithering...");
        super.move(distanceInMeters); //will execute the constructor function on the base class.
    }
}

let sam = new Snake("Sammy the Python");

```
