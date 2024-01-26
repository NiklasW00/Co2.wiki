The following section provides a briefly schema for Django framework, which are necessary to configure: 

Models: models define the data structure of the application, which mapping to database. After configuration data models in models.py, the data models can be migrated into local database.

Views: views handle web requests and return web responses. Views retrieve data from models and pass it to templates to generate HTML, such as user authentication, user input etc..

Forms: forms handle user input and data validation.Django forms simplify the process of handling web forms, which are integrated various of different user application scenarios.

URL Configuration:Django uses URL mapping to determine which view should handle a http request. URL mapping is configured via urls.py, which defining URL patterns and associating them with views.

Templates: templates folder is used to generate web pages, containing HTML data that is banded with Django forms.
Static Files: Static files include CSS data, scripts, and images used to define the features and behaviors of the web pages.

Tests: developers can design unit test for each use case. The test result can be seen in Django terminal
