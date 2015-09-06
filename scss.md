##Variables
We can create variables in scss.

```scss
$font-stack:    Helvetica, sans-serif
$primary-color: #333

body
  font: 100% $font-stack
  color: $primary-color
```

##Nesting
Nesting allows more visibility and organizes our css code as html.

```scss

nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }
  }
}
```

##Partials
We can use partial files, the name has to start with an underscore (example : _partial.scss), and then we can import it in the main file with the following code :

```scss
@import ‘partial’;
```

##Mixins
A @mixin is a prewritten scss code that we can reuse later on our scss file.
```scss
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
     -moz-border-radius: $radius;
      -ms-border-radius: $radius;
          border-radius: $radius;
}

.box { @include border-radius(10px); }
```

