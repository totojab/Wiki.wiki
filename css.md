CSS3
=======

CSS3, la troisième version des Cascading Styles Sheets, est un langage qui décrit la présentation des documents HTML.

## Commentaires
On commente avec : ``` /* mon commentaire */ ```

## Les sélecteurs

#### class et id

Dans le html : ``` <p class= «introduction» > monTexte </p> ```
dans le css : 
```css
.introduction {
mesModifs
} 
```

un id repère une balise html (une et une seule) : 
dans le html : ``` <p id= «intro »> monTexte </p> ```
dans le css : ``` #intro{ mesModifs } ```

#### Des sélecteurs

``` * {} ``` est le sélecteur universel  
``` h2 em {} ``` signifie qu’on agit seulement sur les em des h2.  
``` h2 + p {} ``` signifie qu’on agit seulement sur les p des h2.  
``` a[title] {} ``` agit seulement sur les liens avec un attribut title  
``` a[title= « cliquez ici »] {} ``` agit seulement sur les liens dont le titres est « cliquez ici »  
``` a[title*=« ici »] {} ``` agit sur ceux qui contiennent le mot « ici »  


## Des attributs

####Polices :
Pour ajouter une police
```css
@font-face{
font-family:  « toto »;
src: url(« toto.woff »);
```


####image de fond :
```css
background-image: url(« neige.png »);    
background-attachment: fixed;   /* fixe l’image de fond. */
background-repeat: no-repeat;    /* ne fait pas de mosaïque */
background-repeat : repeat-y;  /* répète en ordonnées seulement */
background-position: top right;
background-color: rgba(x,y,z,a); /* a est l’opacité entre 0 et 1. */
opacity: .8;
```

Ces propriétés peuvent êtres combinées:
```background: url(« soleil.png ») no-repeat top right;```


#### Pour encadrer : 
```css
border: 3px black solid;        /*solid peut être remplacé par dotted, dashed double… */
border-radius: 5px         /*(arrondi) */

h1{
border: 3px black solid;
box-shadow: 5px 10px 10px black;  
text-shadow: 5px 10px 10px black;  
}
```


#### Au survol :
```css
p:hover{
text-decoration: underline;}
```

#### Positionnement : 
   
```css
position:absolute;
bottom: 20px;
right: 0px;

position: fixed;     /*c’est pareil sauf que ça ne  bouge pas quand on scroll.*/

position:relative;      /* Cela décale par rapport à où ça devrait être par défaut.*/
top: 10px;
left: 20px; 

```


####Tableaux

```css
td /* Toutes les cellules des tableaux... */
{
    border: 1px solid black; /* auront une bordure de 1px */
}

table
{
    border-collapse: collapse; /* Les bordures du tableau seront collées (plus joli) */
}
```


titre du tableau : « CSS caption-side » peut prendre deux valeurs, top : le titre sera placé au-dessus du tableau (par défaut), bottom : le titre sera placé en dessous du tableau.


#### Formulaires
On peut ajouter un certain nombre d'autres attributs à la balise <input /> pour personnaliser son fonctionnement :
On peut agrandir le champ avec size.  On peut limiter le nombre de caractères que l'on peut saisir avec maxlength. On peut pré-remplir le champ avec une valeur par défaut à l'aide de value. On peut donner une indication sur le contenu du champ avec placeholder. Cette indication disparaîtra dès que le visiteur aura cliqué à l'intérieur du champ. 

#### ROLE
```css
<div id="content" role="main">
 est accessible par les selecteurs :    
div[role=main]  
#content[role="main"]
```

## Utile
```.foo.bar``` : sélectionne les éléments ayant les deux classes    
```.foo .bar```: sélectionne les éléments de classe bar qui ont un parent de classe foo.
 