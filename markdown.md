Markdown
========
Markdown est un langage de balisage qui offre une syntaxe facile à lire et écrire.

##Headers
```markdown
A First Level Header
====================

A Second Level Header
---------------------

### Header 3

> This is a blockquote.
> 
> This is the second paragraph in the blockquote.
>
> ## This is an H2 in a blockquote

```

##Text style
`<br/>` would return to line.

An other way for **blockquote** is :
```markdown
<blockquote>
NOTE <br/>
This is a blockquote.
</blockquote>
```

```markdown
Some of these words *are emphasized*.
Some of these words _are emphasized also_.

Use two asterisks for **strong emphasis**.
Or, if you prefer, __use two underscores instead__.
```
To insert **links** : 

```markdown
[what will appear](http://mylink.com)
```

Reference-style links allow you to refer to your links by names, which you define elsewhere in your document:
```markdown
I get 10 times more traffic from [Google][1] than from
[Yahoo][2] or [MSN][3].

[1]: http://google.com/        "Google"
[2]: http://search.yahoo.com/  "Yahoo Search"
[3]: http://search.msn.com/    "MSN Search"
```

##Lists
**Unordered** :

```markdown
*   Candy.
*   Gum.
*   Booze.
```
You can also use other chips than * (like + and -).

**Ordered**:

```markdown
1. [WhaTV]()
1. Bround
  1. [Who are we ?]() 
  1. Our market
1. Wiki

```
will render :

1. [WhaTV]()
1. Bround
  1. [Who are we ?]()
  1. Our market
1. Wiki

##Images

```markdown
![alt text](/path/to/img.jpg "Title")
```
Reference-style images:
```markdown
![alt text][id]
[id]: /path/to/img.jpg "Title"
```

A quicker way is to use the following trick : 
* Create an issue on github
* Drag an drop your image in it : your image is stored in a link on github
* insert your link (as in the first method explained in this section). 

##Code
You have to use back-accents.
```markdown
'''mylanguage

my first line of code
my second line of code
my third line of code

'''
```

##Tables

```markdown 
Effort | User Story
--- | --- | ---
1 | A change to a messagebox
2 | -
```

will render :

Effort | User Story
--- | --- | ---
1 | A change to a messagebox
2 | -