# Corporate
The corporate module/app covers the various webpages for the corporate/for companies section of the webpage. This section contains overview about corporate relations opportunities through TBP, who to contact to get involved, and where to download member resumes. The module contains one data model--the corporate resource guide, which is editable by the Corporate Relations Officer (and other web admins). The text for the corporate page is also contained in models.
 
Corporate is predominantly an outward facing page. No credentials  are required to view the content. The only exception is  that sufficient permissions must be present to see/interact with  the page editing. The resumes included in the zip files are generated populated from members' profiles.

The package contains the following files/folders

* corporate/admin.py: Registers the about models to the admin for editing.
* [corporate/models.py](corporate_models): Contains the model classes for the corporate module.
* corporate/tests.py: Currently empty. Can contain unit tests associated with the corporate module.
* corporate/urls.py: Standard django urls file. Maps the urls using regex to the associated views.
* [corporate/views.py](corporate_views): Contains the view logic for the webpages in the corporate section
* [corporate/templates/corporate/](corporate_templates): Contains the templates for displaying the webpages in the corporate section.
