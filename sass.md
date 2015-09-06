#Sass
Sass est un métalangage de feuille de style qui est interprété en CSS.

##Links
http://sass-lang.com/guide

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

##Extend
Using @extend allows you to share a set of CSS properties from one selector to an other.

```scss
.message {
  border: 1px solid #ccc;
  padding: 10px;
  color: #333;
}

.success {
  @extend .message;
  border-color: green;
}

.error {
  @extend .message;
  border-color: red;
}
```

##Operators
Sass has a handful of standard math operators like +, -, *, /, and %.

```scss
.container { width: 100%; }

article[role="main"] {
  float: left;
  width: 600px / 960px * 100%;
}
```


