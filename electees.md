# Electees
The electees module/app covers the various webpages for the electee-specific functions of the website. This section contains the electee resources, interviews, team standings, etc. as well as abilities for those with sufficient permissions to access the results/edit the content. The module contains data models such as `ElecteeGroup`s and others used to assist in the electee process
 
The electee section is both inward and outward facing. No credentials  are required to view the main page which displays the electee resources, teams, and standings. Any further interaction, such as the buttons which allow one to complete a questionnaire, or to edit the electee teams, requires an account and appropriate permissions

The package contains the following files/folders

* electees/admin.py: Registers the electee models to the admin for editing.
* [electees/models.py](electees_models): Contains the model classes for the electees module.
* electees/tests.py: Currently empty. Can contain unit tests associated with the electeesmodule.
* electees/urls.py: Standard django urls file. Maps the urls using regex to the associated views.
* [electees/views.py](electees_views): Contains the view logic for the webpages in the electees section
* [electees/templates/electees/](electees_templates): Contains the templates for displaying the webpages in the electees section.
