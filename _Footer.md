The term CRUD refers to the major functions needed in any database application to allow basic functionality: create, edit, delete and view records. 
Scaffolding is a technique used to generate views and controllers based on the model present in the application. Using scaffolding, you can save your time by creating CRUD operations automatically from your model.
Most of us have noticed that the code we write when creating CRUD resources is repetitive.
CRUD scaffolding is where you use a program to describe your database (tables and fields) and then the program generates the necessary CRUD pages.

In this context, we can say that our package consists of two main parts: **API generator** and **Scaffold generator**.

_With the API generator_, we can easily create the services of the model; _With the scaffold generator_, we can show the relationship of the model with the database and perform CRUD operations for the model.

The reasons we publish this application as a package through the composer:

* The dependencies required by the package you are pulling in are automatically taken care by Composer itself, leaving you free to focus on the programming instead of dependency management.
* When the package you are using gets a new version, a simple composer update will do everything for you without ever needing to do any file management manually.
* Packages offer several advantages: modularity, easier application design, information hiding, added functionality, and better performance.

For more, visit the pages. Have fun!