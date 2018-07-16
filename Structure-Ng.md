# Structure d'un projet Angular

## Component :
Balise HTML personnalisé correspondant à un fragment de HTML-CSS-JS

## Model-Vue-Vue-Model
Le component prend des inputs pour rendre une vue. L'input peut être directement mis en attribut de la balise HTML.

<component title="test"> correspondant dans le template {{title}} et dans TS title : String

Syntaxe HTML spécifique dans les component = [Input] et (Output) et double binding [()].

## Index.html et app.component
CHARGEMENT = **main.ts** avec le bootstrapModule => propriété bootstrap (amorçage de l'appli par AppComponent)

Le component root est le point d'entrée et est le seul et unique lien avec index.html.
Ces deux fichiers sont les deux points d'entrée de l'application.
L'ensemble des scripts javascripts sont appelés en parallèle du chargement de la page (chargement application) et optimisé (minifié ect...).
Le CSS d'un component lui est propre = AUTONOMIE et donc reutilisation.

Le seul contenu de <app-root> peut être une image de chargement de l'application.

## Hierarchie des component : 
**AppModule.ts** encapsule l'ensemble de l'application.

Injection de component dans le **app-root** = app-root niveau le plus haut des component

(Browser Module est  le "context web" mais peut être aussi développé pour du mobile ou du client lourd.)

## Module

Objet Javascript qui encapsule le code Javascript (fonction anonyme dans le TP base javascript).

++ Permet l'import automatique et dynamique => requête AJAX => require.js

++ Module Javascript ECMA6 (avant CommonJS, UMD...)

## Directives
Il existe des directives "natives" d'Angular, attribut en **ng...** :
* [ngStyle] = passage de propriété à un component

* structurelle : *ng... modification de la structure du DOM et considéré comme une template.

Exemple : toujours de l'expression 
<div *ngIf="color !== 'darkred'">

Utilisé sous forme d'attribut HTML dans un component.
Correspond à un traitement de l'état d'un élément du DOM

Exemple :

<button disableWhenNotValid="{{variable, expressions évaluée...}}">

ou utilisation d'event du DOM :

<button (click)="debug($event)"> appel à une fonction avec l'objet d'event = $event





