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

