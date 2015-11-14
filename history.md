# History
The history module/app covers the various webpages for the publications (articles, etc.) of the website. It also contains the data models for much of the generic history information (officers, policies, etc.) as well as the web pages and logic for the compilation of the chapter project reports each year. The pages are predominately outward-facing but typically have extra logic for users with appropriate permissions. The report compilation is inward.
 


The package contains the following files/folders

* history/admin.py: Registers the history models to the admin for editing.
* history/auxiliary_scripts.py: Miscellaneous scripts used rarely and manually.
* [history/forms.py](history_forms): The forms associated with the history models/module.
* [history/models.py](history_models): Contains the model classes for the history module.
* history/tests: Might as well be empty. Contain the empty unit tests associated with the history module.
* history/urls.py: Standard django urls file. Maps the urls using regex to the associated views.
* [history/views.py](history_views): Contains the view logic for the webpages in the history section
* [history/templates/history/](history_templates): Contains the templates for displaying the webpages in the history section.
