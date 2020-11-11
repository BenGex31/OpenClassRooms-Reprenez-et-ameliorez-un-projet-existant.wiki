# Documentation technique

## 1. Technologie

Le site est développé en **HTML5** concernant le langage de mise en fonds, en **CSS3** pour la mise en forme et en **Javascript** (ECMAScript 5) pour la programmation fonctionnelle.

Utilisation du Framework **Jasmine** pour la réalisation des tests unitaires de cette application.

## 2. Arborescence

Projet 8
* **index.html**
* **licence.md**
* **package.json**
* **js**
   * app.js
   * controller.js
   * helpers.js
   * model.js
   * store.js
   * template.js
   * view.js
 * **nodes_modules**
   * jasmine-core
   * todomvc-app-css
   * todomvc-common
 * **test**
   * ControllerSpec.js
   * SpecRunner.html

Le fichier **index.html** lance l’application dans le navigateur.

Le fichier **package.json** liste les dépendances nécessaires à installer avec npm.

Le dossier **js** contient tous les fichiers JavaScript nécessaires pour le fonctionnement de l’application.

Le dossier **node_modules** contient toutes les packages node / dépendances nécessaires au projet : les feuilles de style CSS de l’application et le Framework Jasmine pour la réalisation des tests unitaires.

Le dossier test contient les tests unitaires qui utilisent Jasmine : un fichier JavaScript et une page html pour
visualiser les résultats de tests.

## 3. Architecture MVC

L'application est structurée sur une architecture de type **MVC** (Model / View / Controller).

L’objectif du MVC est de séparer la logique du code en trois parties distinctes :
* **Model** : élément qui contient les données et la logique en rapport avec les données (lecture,
enregistrement, validation).
* **View** : partie visible de l’application, elle contient des éléments visuels ainsi que la logique nécessaire pour
afficher les données issues du modèle.
* **Controller** : élément qui fait le lien entre le modèle et la vue, il s’occupe des changements suite aux
actions de l’utilisateur et modifie les données du modèle et de la vue.

## 4. Les fichiers Javascript

### helpers.js

Ce fichier permet de simplifier la syntaxe de JavaScript sans avoir à utiliser une bibliothèque lourde comme jQuery. Il crée des fonctions réutilisables et fournit ainsi des raccourcis utilisés dans les principaux fichiers. Cela permet également de garder un code clair.
* **qs** : simplifie la méthode querySelector, récupère le premier élément HTML d’après un argument
sélecteur (selector) à l’intérieur d’un autre élément (scope).
* **qsa** : simplifie la méthode querySelectorAll, récupère tous les éléments HTML d’après un argument
sélecteur (selector) à l’intérieur d’un autre élément (scope).
* **$on** : créé un écouteur d’évènement à l’aide de la méthode addEventListener sur l’élément choisi.
* **$delegate** : créé un gestionnaire d’évènements sur un élément existant ou futur.
* **$parent** : récupère le parent d’un élément HTML en précisant la balise recherchée (tagName).

### store.js

Ce fichier permet la création de la base de données de l’application. Un nouvel objet base de données (store) sera stocké dans le **LocalStorage** du navigateur. Ainsi les données de la todolist seront stockées de cette manière. Ces méthodes ne sont appelées que dans le fichier **model.js**
* **Store** : crée une nouvelle base de données dans le LocalStorage du navigateur si elle n’existe pas déjà.
La base de données est un tableau d’objets qui représentent les différentes entrées (tâches) de la todolist.
* **Store.prototype.find** : récupère une donnée dans la base de données à partir d’une requête (query).
* **Store.prototype.findAll** : récupère toutes les données de la base de données.
* **Store.prototype.save** : enregistre (si elle n’existe pas) ou met à jour (si elle existe) une entrée dans la
base de données (avec un ID unique).
* **Store.prototype.remove** : supprime une entrée de la base de données (d’après sont ID).
* **Store.prototype.drop** : efface entièrement la base de données.

### app.js

Ce fichier sert de point d’entrée de l’application. Il permet de lancer l’application, d’initialiser la base de données (store), le modèle (model), le template (template), la vue (view) et le contrôleur (controller).
* **Todo** : initialise l’ensemble de l’application.
* **setView** : gère le chargement de la vue via le contrôleur en fonction de l’url. La fonction est appelée au chargement de la page et lors de changement d’url (#/, #/active, #/completed).

### controller.js

Ce fichier permet de faire le lien entre la base de données (Model) et l’interface du site (view) selon les actions de l’utilisateur.
* **Controller** : créé un lien entre le modèle et la vue.
* **Controller.prototype.setView** : initialise la vue en fonction de l’url demandée.
* **Controller.prototype.showAll** : affiche toutes les entrées de la base.
* **Controller.prototype.showActive** : affiche toutes les entrées actives de la base.
* **Controller.prototype.showCompleted** : affiche toutes les entrées terminées de la base.
* **Controller.prototype.addItem** : ajoute une nouvelle entrée dans la base.
* **Controller.prototype.editItem** : déclenche le mode édition d’une entrée.
* **Controller.prototype.editItemSave** : enregistre la modification d’une entrée.
* **Controller.prototype.editItemCancel** : annule la modification d’une entrée.
* **Controller.prototype.removeItem** : supprime une entrée de la base.
* **Controller.prototype.removeCompletedItems** : supprime toutes les entrées terminées.
* **Controller.prototype.toggleComplete** : termine ou active une entrée dans la base (coche/décoche).
* **Controller.prototype.toggleAll** : termine ou active toutes les entrées dans la base (coche/décoche).
* **Controller.prototype._updateCount** : met à jour le nombre d’entrées actives restantes.
* **Controller.prototype._filter** : filtre les entrées en fonction de leur statut (All, Active ou Completed).
* **Controller.prototype._updateFilterState** : met à jour le statut sélectionné de la navigation du filtre.

### model.js

Ce fichier sert à gérer les données. Il s’occupe de récupérer et de gérer les informations dans la base de données. Il créé un nouveau modèle de base de données en se connectant au LocalStorage du navigateur (via store). Il utilisera les méthodes du fichier Store.js pour effectuer les opérations sur la base de données, qui seront appelées via le contrôleur.
* **Model** : créé un nouveau modèle et lui associe une base de données (LocalStorage).
* **Model.prototype.create** : créé un nouveau modèle pour la todo.
* **Model.prototype.read** : récupère dans la base un modèle todo selon une requête (ID ou nom). Si l’argument requête n’est pas renseigné, cela retourne toutes les entrées de la base.
* **Model.prototype.update** : met à jour une entrée en la sauvegardant dans la base de données (LocalStorage) selon son ID.
* **Model.prototype.remove** : supprime une entrée de la base de données (LocalStorage) selon son ID.
* **Model.prototype.removeAll** : supprime toutes les données de la base de données (LocalStorage).
* **Model.prototype.getCount** : retourne le compte de toutes les entrées.

### view.js

Ce fichier gère l’affichage et la manipulation du DOM. Les changements d’états du template HTML s’effectuent ici. Ce fichier permet de mettre à jour le visuel de l’application. La fonction view permet deux types d’actions : attacher un évènement d'une tâche donnée avec un gestionnaire d'évènement (bind) et faire le rendu d'une commande avec ses options (render).
* **View** : définit le template à utiliser et prépare les éléments à cibler via les class CSS.
* **View.prototype._removeItem** : supprime l’élément contenant une entrée selon son ID.
* **View.prototype._clearCompletedButton** : affiche ou cache le bouton « Clear completed ».
* **View.prototype._setFilter** : active le bouton de filtre sélectionné (All, Active Completed).
* **View.prototype._elementComplete** : barre une entrée si elle a la classe « .completed », et enlève la barre sinon.
* **View.prototype._editItem** : gère l’affichage d’une entrée existante lors de la modification de son titre.
* **View.prototype._editItemDone** : retourne à l’affichage initial d’une entrée qui vient d’être modifiée.
* **View.prototype.render** : lance une des fonctions d’affichage suivantes selon la commande en paramètre.
  * **showEntries** : affiche les entrées.
  * **removeItem** : supprime une entrée.
  * **updateElementCount** : actualise le nombre d’entrées.
  * **clearCompletedButton** : actualise l’affichage du bouton « Clear completed ».
  * **contentBlockVisibility** : affiche ou cache le footer de la todolist selon la présence d’entrées ou non dans la liste.
  * **toggleAll** : change le statut de toutes les entrées en terminé (« completed »).
  * **setFilter** : gère l’affichage selon les filtres.
  * **clearNewTodo** : vide le champ de texte pour ajouter une nouvelle entrée.
  * **elementComplete** : gère l’affichage d’une entrée terminée (« completed »).
  * **editItem** : gère l’affichage d’une entrée en cours d’édition.
  * **editItemDone** : gère l’affichage d’une entrée après modification.
* **View.prototype._itemId** : rècupère l’ID d’une entrée.
* **View.prototype._bindItemEditDone** : gère l’affichage lors de la perte de focus d’une entrée en cours d’édition.
* **View.prototype._bindItemEditCancel** : gère l’affichage d’une entrée dont la modification est annulée.
* **View.prototype.bind** : gestionnaire d’évènements qui permet d’effectuer un rendu particulier en fonction des actions réalisées par l’utilisateur (évènement rentré en paramètre).

### template.js

Ce fichier permet de fournir une trame HTML pour chaque nouvelle entrée ajoutée. Le template est gérée et actualisée par le fichier **view.js**.
* **Template** : génère un template HTML par défaut.
* **Template.prototype.show** : récupère le template par défaut et y injecte les informations de la nouvelle entrée.
* **Template.prototype.itemCounter** : affiche le nombre d’entrées actives restantes.
* **Template.prototype.clearCompletedButton** : affiche le bouton « Clear completed » dès qu’une entrée est terminée.

## 5. Fonctionnement général

Comme vu précédemment, le fichier helpers.js fournis des raccourcis qui sont utilisés dans les principaux fichiers. Nous avons ensuite six classes : **store**, **model**, **template**, **view**, **controller** et **app**.
* Le fichier **app.js** sert de point d’entrée de l’application. En effet, il va initialiser les différents objets.
* Lors d'une action ou de changements causés par l’utilisateur, le fichier **controller.js** notifie **model.js** pour mettre à jour la base de données, et **view.js** pour mettre à jour le visuel.
* Le fichier **store.js** enregistre la donnée elle-même dans le LocalStorage et le fichier **model.js** communique avec le fichier **store.js**.
* Le fichier **view.js** met en place la page HTML en communiquant avec le fichier **template.js**.

## 6. Tests unitaires
Les tests sont détaillés dans le fichier **ControllerSpec.js** situé dans le dossier test. Pour les lancer, il suffit d’ouvrir le fichier **SpecRunner.html**, également situé dans le dossier test, dans votre navigateur.

**Les tests suivants ont été complétés** : 
* _should show entries on start-up_
* _should show active entries_
* _should show completed entries_
* _should highlight "All" filter by default_
* _should highlight "Active" filter when switching to active view_
* _should toggle all todos to completed_
* _should update the view_
* _should add a new todo to the model_
* _should remove an entry from the model_

Plus d'informations sur l'utilisation du Framework Jasmine => [Lien github](https://jasmine.github.io/)