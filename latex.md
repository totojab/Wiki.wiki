LaTex
======

LaTex est un langage et un système de composition de documents.

##Avant de commencer

* Pour transformer un fichier LaTeX (.tex) en PDF (.pdf), on passe par une étape dite de compilation.
* La compilation d'un document se déclenche grâce à des raccourcis présents dans l'éditeur LaTeX. Il est aussi possible d'utiliser la ligne de commande. Il suffit de taper : pdflatex fichier.tex.
* Certains caractères spéciaux (comme $ # & %...) doivent être précédés d'un backslash (\textbackslash) pour être insérés dans un texte (L'oubli d'un backslash devant ces caractères spéciaux peut entraîner de multiples erreurs et bugs lors d'une compilation.).
* Un document LaTeX peut être de type article, book, letter ou report selon le type de document que vous souhaitez écrire.
* Nous écrirons le contenu de notre document à l'intérieur de l'environnement document, c'est-à-dire entre les commandes \begin{document} et \end{document}.

##Premiers Pas
####Appeler un package

La commande ``` \usepackage[option]{type} permet d'appeler un package ``` . Elle se place juste après la ligne dédiée à la commande ``` \documentclass``` 

####Mise en page

Effort | User Story
--- | --- | ---
Partie | \part{nom de la partie} 
Chapitre | \chapter{nom du chapitre}
Section | \section{nom de la section}
Sous-section | \subsection{nom de la sous section}
Sous-sous-section | \subsubsection{nom de la sous sous section}
Paragraphe | \paragraph{nom du paragraphe}
Sous-paragraphe | \subparagraph{nom du sous paragraphe}