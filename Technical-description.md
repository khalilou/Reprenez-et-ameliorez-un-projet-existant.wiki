Voici une description des fichiers qui gèrent le fonctionnement de notre application :

# Controller.js : 
Le contrôleur va demander au modèle les données, les analyser, prendre des décisions et renvoyer le texte à afficher à la vue.
Ce fichier est constituer de plusieurs fonctions, voici une description de son fonctionnement : 
* Controller: Creates a link between the model and the view.
* Controller.prototype.setView: Loads and initializes the view.
* Controller.prototype.showAll: Will get all items and display them in the todo-list.
* Controller.prototype.showActive: Renders all active tasks.
* Controller.prototype.showCompleted: Renders all completed tasks.
* Controller.prototype.addItem: An event to call whenever you want to add an item. Pass in the event object and it'll handle the DOM insertion and saving of the new item (Todo).
* Controller.prototype.editItem: Modifies the title of a todo.
* Controller.prototype.editItemSave: Save a todo whose title has been modified.
* Controller.prototype.editItemCancel: Cancels the modification of the title of a todo.
* Controller.prototype.removeItem: By passing in an ID as param it'll find the DOM element matching that ID, remove it from the DOM and also remove it from storage.
* Controller.prototype.removeCompletedItems: Removes all completed todos.
* Controller.prototype.toggleComplete: Check or uncheck a particular todo.
* Controller.prototype.toggleAll: Check or uncheck all todos.
* Controller.prototype._updateCount: Updates the number of todos in the list.
* Controller.prototype._filter: filters the todo items, based on the active route.
* Controller.prototype._updateFilterState: updates the filter nav's selected states

# Modele.js : 
Cette partie gère les données de l'application. Son rôle est d'aller récupérer les informations « brutes » dans le local storage, de les organiser et de les assembler pour qu'elles puissent ensuite être traitées par le contrôleur.

* Storage: object A reference to the client side storage class
* Model: Creates a new Model instance.
* Model.prototype.create: Create a new todo model.
* Model.prototype.read: Finds and returns existing storage models.
* Model.prototype.update: Updates a model. by giving it an ID, data to be updated, and a callback to fire when the update is complete.
* Model.prototype.remove: Removes a model from storage.
* Model.prototype.removeAll: Removes all models from storage.
* Model.prototype.getCount: Returns a count of all todos.

# Store.js : 
Ce fichier va créer de nouveaux objets qui serviront de base de données de notre application et va le stocker dans le local storage.
* Store: Creates a new client-side storage object and will initialize to an empty collection if no collection exists.
* Store.prototype.find: Used to finds items based on a query given as a JS object.
* Se.tore.prototype.findAll: Will retrieve all data from the collection.
* Store.prototype.save: Save a new item, or update an already existing item in the collection.
* Store.prototype.remove: Will remove an item from the Store based on the item's ID.
* Store.prototype.drop: Will drop all storage.

# Template.js : 
Il contient le template de l'application. Le code HTML n'est pas géré dans la vue mais dans le fichier template.js
* Template: Provides a default template of our app.
* Template.prototype.show: Creates an HTML string and returns it for placement in your app.
* Template.prototype.itemCounter: Displays a counter of how many to-dos are left to complete.
* Template.prototype.clearCompletedButton: Updates the text within the "Clear completed" button.

# View.js : 
Cette partie se concentre sur l'affichage. Elle ne fait presque aucun calcul et se contente de récupérer des variables pour savoir ce qu'elle doit afficher.
* View: Defines the template of the app.
* View.prototype._removeItem: Remove a todo.
* View.prototype._editItem: Manage the display when editing the title of an existing todo.
* removeItem: remove a todo.
* updateElementCount: update the number of todos.
* setFilter: Controls the display of filters.
* editItem: Manage the display of a todo being edited.