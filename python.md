##Python Basics  
Python est un langage de programmation objet multiplateformes. Il favorise la programmation impérative structurée, fonctionnelle et orientée objet.   

```
__author__ = 'eliottJabes'
```   
in the beginning of your document.   

```str = "hello" ```   

``` 
for i in range(1, 5):
    print i
```
affiche tous les entiers de 1 à 4
  
``` range(4) ``` renvoie un tableau de 0 à 3   

``` 
a = [0,2,4]  
b = [1,4,2]  

for i,j in zip(a,b):
    i + j  
```    
renvoie la somme des deux vecteurs   


``` 
for i,j in enumerate(a):
    print i
    print j 
```   renvoie les indices et les valeurs de a   

``` [i**2 for i in range(20)]```    renvoie le tableau des carré de 0 à 19

```[chr(ord(i) + 2) for i in 'hello']``` renvoie un tableau avec chaque lettre de hello +2 dans l'alphabet   
``` "".join([chr(ord(i) + 2) for i in 'hello'])``` renvoie la même chose mais en string directement

```[i for i in a if i % 4 == 0]``` renvoie un tableau avec tous les nombres du tableau a qui sont divisibles par 4   
```['ok' if i % 4 == 0 else 'no' for i in a]``` renvoie un tableau avec 'ok' ou 'non' si le nombre est divisble par 4   

```import scipy``` importe une bibliothèque d'image

```scipy.maFonction``` maFonction de scipy   

```from scipy import misc``` import misc function from scipy librairy   
```misc.imread('my/path')``` import my image   

```a = [2,4,5,2,4]```  
```a[1:3]``` renvoie tous les éléments des indexes 1 à 3   
```a[-3:]``` renvoie les trois derniers éléments   
```a[:]``` renvoie tout le tableau   
```a[::2]``` renvoie un élément sur deux   
```a[::-1]``` renvoie le tableau à l'envers   

```
len([i for i in range(2,n) if n%i == 0]) == 0
```   
 affiche true si n est premier  

``if i in a```  
renvoie true si i est dans le tableau a   
