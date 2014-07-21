# about/models.py

Contains the model classes associated with the about module

## AboutSlideShowPhoto
Necessary information for the images used for the  slideshow on the about page.

### Custom methods:
N/A

### Fields:
** photo **: A stdimage field containing the particular photo (link to the file).
** active **: A boolean field determining whether the photo should be shown or not.
** title **: A text field determining the title of the photo used in the caption.
** text **: A text field determining the text used in the photo caption.
** link **: An optional charfield which holds a link that should be gone to if the photo is clicked.

## JoiningTextField
Text for one of the sections of the joining page.  Can select a section and add text for it so that  editing of html is not required. No new records should need be added, instead the existing ones can be edited so that there is one and only one entry per section type.

### Custom methods:
N/A

### Fields:
** Section **: A choice field (charfield) that allows selection of the section of the joining page that the text is associated with. Choices are
    - * EL *: Eligibility Requirements
    - * Y *: Why Joing TBP
    - * UG *: Undergrad Requirements
    - * GR *: Grad Requirements

** Text **: A text field with the actual text to display. Supports markdown syntax.
