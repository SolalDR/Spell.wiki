# Bard 

Librairie permettant de créer des interfaces 2.5D basé sur la librairie THREE.js
Son champs d'action commence au lancement d'un livre et continue jusqu'à son arrêt. 

## Architecture 

```
components
  |- Dictionnary 
  |- SpeechRecognition
elements
  |- Character
  |- Mesh
  |- Text
utils
  |- Animation
  |- Clock
  |- Easing
  |- Event
  |- OrbitControl
- Book
- BookNavigator
- Element
- Fragment 
- Action
- Scene
```
## Book 

L'objet Book correspond au livre couramment lu. C'est donc l'objet le plus haut niveau de bard puisque c'est le singleton contenant l'ensemble des fragments. Selon le type de livre qui est lu, l'objet Book peut ou non disposé d'un objet `Scene` agissant en surcharge de la scène THREE.js. 

### BookNavigator
Cet objet permet comme son nom l'indique de naviguer dans le livre. Il assure donc le passage d'un fragment à un autre. 

## Fragment 

Un fragment est un morceau de livre. On peut l'assimiler à une scène. Un livre est composé d'une multitude de fragments lié entre eux. Chaque fragment dispose de son propre contexte dans lequel il peut animer des élements, afficher du texte, intéragir avec l'utilisateur, etc... Il s'agit en quelques sortes du contrôleur faisant le pont entre les actions de l'utilisateur sur les élements et le déroulement de l'histoire. 

## Element
Un élement est une division de fragment présentant une ou plusieurs intéractions avec l'utilisateur. Il existe plusieurs élements : 
- Text
- Mesh
- Character

Appartenant aux types: 
- text
- image
- sound
- obj3d
- obj2d

Chacun ont leurs propre comportements, méthodes et intéractions.
Chaque élément est stocké dans le dossier `/elements` et doit étendre l'objet `Element.js`.

## Action
Une action est le lien entre une intéraction de l'utilisateur ou un callback avec un changement dans l'état d'un des élement. 

## Utils

Que des classes utils agissant en helpers. 
- Animation : Permet d'animer facilement un changement de propriété. 
- Clock : Outils de raf classique
- Easing : Une liste de fonctions de easing 
- Event : Une classe abstraite implémentant un système évenementiel simple mais efficaces
- OrbitControl : L'OrbitControl de THREE.js, utile pour débugger.

## Components

Les components représentent des fonctionnalités indépendantes du rendu. Ils peuvent avoir un rôle dans l'intéraction avec l'utilisateur comme dans le cas de SpeechRecognition ou dans le chargement de ressource, etc...

#### SpeechRecognition
Il s'agit de l'objet permettant de manipuler les API de SpeechRecognition. A l'avenir il permettra de passer de Annyang à Google rapidemment. Il agit en surcouche pour ajouter, supprimer des commandes, mettre en pause son activité, proposer une interface de debuggage ou d'intéraction...

## Elements

 