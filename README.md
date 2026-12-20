# Bienvenue dans My Css Is Easy I

## Tâche
Le but est de créer une page web (index.html) avec sa feuille de style (style.css), en utilisant uniquement Flexbox, sans float.

La page doit être responsive, avec deux affichages :
- Mobile (moins de 640px) : toutes les sections les unes sous les autres : HEADER, HERO, CONTENT, SIDEBAR, FOOTER.
- Ordinateur (plus de 640px) : CONTENT et SIDEBAR côte à côte, les autres sections sur toute la largeur.

Chaque section affiche son nom et a une couleur imposée : header #00B7EB, hero #FF0000, content #00FF00, sidebar #800080, footer #444444. La difficulté est de passer d'une disposition à l'autre selon la taille de l'écran, avec seulement des balises div.

## Description
J'ai construit la page en HTML et CSS :
1. Dans index.html, un bloc `container` contient toutes les sections. CONTENT et SIDEBAR sont regroupées dans un bloc `main`.
2. Dans style.css, `container` et `main` utilisent `display: flex` avec `flex-direction: column` : c'est l'affichage mobile, par défaut.
3. Chaque section a un `padding` de 20px et sa couleur de fond.
4. Une media query `@media screen and (min-width: 640px)` passe `main` en `flex-direction: row` et donne `flex: 1` à CONTENT et SIDEBAR : sur ordinateur, elles se partagent la largeur à parts égales.
5. `margin: 0` sur le body retire la marge ajoutée par certains navigateurs, et `box-sizing: border-box` évite les débordements.

## Installation
Aucune installation nécessaire. Il suffit d'un navigateur web.

## Utilisation
Ouvrez index.html dans un navigateur, puis réduisez ou agrandissez la fenêtre pour voir la page passer de l'affichage mobile à l'affichage ordinateur.

### L'équipe
DOUANLA FOPA Junior
