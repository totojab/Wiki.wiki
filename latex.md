LaTex
======

LaTex est un langage et un système de composition de documents.

##Premiers pas

* Pour transformer un fichier LaTeX (.tex) en PDF (.pdf), on passe par une étape dite de compilation.
* La compilation d'un document se déclenche grâce à des raccourcis présents dans l'éditeur LaTeX. Il est aussi possible d'utiliser la ligne de commande. Il suffit de taper : pdflatex fichier.tex.
* Certains caractères spéciaux (comme $ # & %...) doivent être précédés d'un backslash (\textbackslash) pour être insérés dans un texte (L'oubli d'un backslash devant ces caractères spéciaux peut entraîner de multiples erreurs et bugs lors d'une compilation.).
* Un document LaTeX peut être de type article, book, letter ou report selon le type de document que vous souhaitez écrire.
* Nous écrirons le contenu de notre document à l'intérieur de l'environnement document, c'est-à-dire entre les commandes \begin{document} et \end{document}.

##Premiers Pas
####Appeler un package

La commande ``` \usepackage[option]{type} permet d'appeler un package ``` . Elle se place juste après la ligne dédiée à la commande ``` \documentclass``` 

####Mise en page

Type | Syntaxe
--- | --- | ---
Partie | \part{nom de la partie} 
Chapitre | \chapter{nom du chapitre}
Section | \section{nom de la section}
Sous-section | \subsection{nom de la sous section}
Sous-sous-section | \subsubsection{nom de la sous sous section}
Paragraphe | \paragraph{nom du paragraphe}
Sous-paragraphe | \subparagraph{nom du sous paragraphe}

Pour recommencer la numérotation pour les annexes on utilise la commande \appendix. Elle se place entre le contenu et les annexes.

\backmatter se place avant le chapitre épilogue, les index et bibliographies (que nous apprendrons à créer par la suite). Il a pour effet de stopper la numérotation des chapitres, mais pas la numérotation des pages.

####Page de garde
* le titre du document (commande \title{votre titre}) ;
* l'auteur (commande \author{les noms des auteurs}) ;
* la date (commande \date{la date que vous souhaitez}).

Ces trois éléments sont introduits avant la commande \begin{document}, et une quatrième commande \maketitle se place juste après \begin{document} afin de faire comprendre à LaTeX que vous souhaitez composer une page de garde avec les trois éléments cités plus haut.

####Marges

```
\usepackage{layout}
\usepackage[top=2cm, bottom=2cm, left=2cm, right=2cm]{geometry}
```

![capture d ecran 2015-09-08 a 19 22 39](https://cloud.githubusercontent.com/assets/6795299/9740755/0d8a6c32-565f-11e5-81bf-251d10963c57.png)


##Syntaxe courante

####Interlignes 

Afin d'obtenir des interlignes personnalisés, il faut utiliser le package setspace ainsi que les commandes \onehalfspacing et \doublespacing dans le préambule, qui permettent d'obtenir dans tout le document un interligne respectivement 1,5 et 2 fois plus grand que l'interligne habituel.

```
\section{interligne intermédiaire}
\begin{onehalfspace}
Un autre paragraphe.
\end{onehalfspace}
```

####Listes

à puces :
```
\begin{document}
 
\begin{itemize}

\item Un canard.
\item Un mammouth.
\item Un canard.
\item Un mammouth.
\item[@] Une pintade.        % En plaçant un @ entre crochets après \item, j'ai transformé la puce en @
\item[0] Un lapin.

\end{itemize}
```

numérotées :
```
\documentclass{article}
\begin{document}
\begin{enumerate}
\item un canard
\item un mammouth
\end{enumerate}
\end{document}
```

Listes de description :
```
\documentclass{article}
\begin{document}
\begin{description}
\item[Un canard :] bestiole qui fait coin.
\item[Un poulpe :] bestiole qui fait bloub.
\item[Un ornithorynque :] bestiole qui fait rire.
\item[Un ours :] bestiole qui fait mal.
\end{description}
\end{document}
```

#### En-têtes et Pieds de pages

Pour utiliser un couple en-têtes / pieds de page, il vous suffira de choisir ce que LaTeX appelle un style. Ces trois styles sont :
* le style plain : il permet d'insérer le numéro de page au milieu du pied de page ;
* le style headings : il permet d'insérer le nom du chapitre et le numéro de page en en-tête. Le pied de page est vide ;
* le style empty : l'en-tête et le pied de page sont vides.

Pour donner un style à une page en particulier, il suffit d'utiliser la commande ``` \pagestyle{nom du style} ``` que nous insérerons au début de la page à modifier.

#### Graisse, style taille
https://fr.wikibooks.org/wiki/LaTeX/Mise_en_forme_du_texte

#### Couleur
Pour la coloration du texte, nous utiliserons le package color.
Ce package propose par défaut huit couleurs (black, white, red, green, blue, yellow, magenta et cyan), que vous pourrez utiliser pour colorer du texte via la commande suivante :

``` \textcolor{couleur}{texte en couleur} ```

On peut aussi définir une nouvelle couleur :

``` 
\definecolor{le nom choisi sans espace}{gray}{le nombre à deux décimales}   ou alors 
\definecolor{le nom de couleur choisi}{rgb}{taux de rouge entre 0 et 1,taux de vert,taux de bleu}
```

####Images

``` \usepackage{graphicx} ``` : pour charger le package images
``` \includegraphics[scale=1.5]{poulpy.png} ``` : après avoir placé poulpy.png dans le dossier tex du document en question
``` \includegraphics[scale=1.5]{poulpy.png} ``` :  pour gérer la taille, ou encore :
``` \includegraphics[height=200, width=600]{poulpy.png} ``` : (mais pb de proportions)
``` \includegraphics[angle=45]{poulpy.png} % Poulpy en biais ``` : rotation

pour intégrer une image à un paragraphe : 
```
\usepackage{wrapfig}

\begin{wrapfigure}[nombre de lignes]{placement}{largeur de l'image en cm}
\includegraphics[width=largeur en cm]{votre image}
\end{wrapfigure}
Votre paragraphe, sans saut de ligne entre \end et le paragraphe
 
```

Le placement se définit à partir des lettres :
* l pour placer l'image à gauche ;
* r pour placer l'image à droite ;
* o pour placer l'image à l'extérieur, c'est-à-dire à droite pour une page impaire et à gauche pour une page paire ;
* i pour placer l'image à l'intérieur, c'est-à-dire à gauche pour une page impaire et à droite pour une page paire.

####Légendes

Légendes 

``` 
\begin{figure}
\begin{center}
\includegraphics{poulpy.png} 
\end{center}
\caption{Poulpy est multicolore}
\label{Poulpy est multicolore}
\end{figure}
```

####Sommaire

``` \tableofcontents``` :  pour afficher une table des matières à l’endroit qu’on veut
(juste après \begin{document} si on veut un sommaire)

```\renewcommand{\contentsname}{Votre nouveau titre}``` : Dans le corps du document,avant la commande \tableofcontents.

