# corporate/models.py

Contains the model classes associated with the corporate module

## CorporateTextField
Contains the text for the corporate page. Can select a section and add text for it so that  editing of html is not required. No new records should need be added, instead the existing ones can be edited so that there is one and only one entry per section type.

### Custom methods:
N/A

### Fields:
**section**: A choice field that determines which block of text this is. Choices are
* _OP_: Corporate Involvement Opportunities
* _CT_: Contact Info  
* _OT_: Other  

**text**: A text field that contains the actual text for display (rendered using Markdown).   

## CorporateResourceGuide
A wrapper for a file for the TBP corporate resource guide. 

### Custom methods:
N/A

### Fields:
**active**: A boolean field used to specify if this guide is active (used in the resume zips) or not.  
**name**: The name of the resource guide.   
**resource_guide**: The actual file itself. A pdf file field.