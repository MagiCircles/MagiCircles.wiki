*↑ Parent: [[Tutorials]]*

*← Previous: [[Files tree]]*

![](http://i.imgur.com/9M0K2G3.png)

MagiCircles' most powerful feature is the collections, or "MagiCollections".

In programming terms, MagiCollections are the equivalent of CRUD views (Create, Read, Update, Delete).

Pretty much everything in MagiCircles is represented using a collection.

Collections are the link between a database table and its views. It also handles some logic like routing and permissions.

Collections should be used to represent game elements such as cards, characters, songs, levels, pokémons, etc, or website elements such as users, activities, reports, etc.

It's super easy to create a collection, and they will automatically provide pages to view, list, add and edit items. Views are also available in Ajax to allow loading in a modal.

![Example of collections](http://i.imgur.com/oGPEjiZ.png)

Collections are generally composed of:

- The database: a class that inherits from `MagiModel` that corresponds to django model, with some extra helpers.
  - See ⎡[[MagiModel]]⎦
- The MagiCollection: a class that inherits from `MagiCollection` that will contain all the configuration of the views, and more.
  - See ⎡[[MagiCollection]]⎦
- (Optional) The form: one or more classes that inherit from `MagiForm` that correspond to django forms, with some extra checks. Used to add/edit.
  - See ⎡[[MagiForm]]⎦
- (Optional) The filters: class that inherits from `MagiFilter` that correspond to a django form and is used to search / filter results in the list page.
  - See ⎡[[MagiFiltersForm]]⎦
- (Optional) Fields views: a class that lets you configure how each field in an item looks like when displayed using the default item view, list table view or list ordering.
  - See ⎡[[MagiFields]]⎦

# → Next: [[MagiModel]]