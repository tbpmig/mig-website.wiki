# corporate/models.py

Contains the model classes associated with the corporate module

## Company
Instances of this class represent companies.  Company is a building block model defined by how other models interact with it. 
### Attributes
**name**: Character Field. Maximum Length: 256. Represents the full, legal name of the company.  
**hq_location**: Character Field. Maximum Length: 256. Represents the city, state, etc. where the company’s headquarters is located  
**job_field**: Multiple reference to JobField object. The industry/job field of the company.  
### Custom Methods
None.

## CompanyContact
These represent the contacts for the corporate relations program. This class is an abstract base class that defines the interface for interacting with contacts.  
### Attributes
**company**: Reference to `Company `object. The company the contact works for.  
**address**: Character Field. Maximum Length 512. Represents the mailing address of the contact (optional).  
**has_contacted**: Boolean Field. `True `if the contact has been in contact with MI-G.  
**personal_contact_of**: Reference to [[MemberProfile|mig_main_models]] object. If the contact is someone that a member knows personally, the member is referenced here (optional).  
**speaking_interest**: Boolean Field. `True `if the contact has expressed an interest in speaking at a meeting or other similar event.  
**gets_email**: Boolean Field. `True `if the contact should get the mass email.  

### Custom Methods
`+get_contacts(**kwargs)`: Returns a list of all the contacts associated with the query provided in the `**kwargs` argument.  
`-get_email`: Returns the email for the given contact based either on their member profile or the email in the derived class.  
`-get_phone`: Returns the phone number for the given contact based on their member profile or the email in the derived class.  
`-get_name`: Returns the name of the contact based on their member profile or the name in the derived class.  
`-get_bio`: Returns the short bio associated with the member profile or the bio in the derived class.  
`-is_member`: Returns `True `if the contact is a MI-G member.  
`-is_member_other_chapter`: Returns `True `if the contact is a TBP but not a MI-G member.  
`-get_init_chapter`: Returns the contact’s initiating TBP chapter if applicable, otherwise `None`.  

## CorporateEmail
### Attributes
**subject**: Character Field. Maximum Length 512. The email subject. Must include `<<company_name>>` to placehold for the company’s name.  
**salutation**: Character Field. Maximum Length 64. The greeting that will precede the contact’s name.  
**text**: Text Field. The actual email body. Should contain the flag `<<extra_text>>` which inserts one of the mig_alum_text or the other extra text options as appropriate (if the contact is not an alum and has not been in contact before but is a personal contact of someone, that information will be inserted into <<extra_text>>).  
**mig_alum_text**: Text Field. The text to be inserted at `<<extra_text>>` if the contact is an MI-G alum. Must be a complete sentence including a period.  
**other_tbp_alum_text**: Text Field. The text to be inserted at `<<extra_text>>` if the contact is a TBP alum from a chapter other than MI-G. Must be a complete sentence including a period.  
**previous_contact_text**: Text Field. The text to be inserted at `<<extra_text>>` if the contact is not a TBP alum but has reached out to the chapter previously.  
**active**: Boolean Field. Indicates if this is the active email.  

### Custom Methods
`-send_corporate_email`: Sends the email to all company contacts who should receive it.  

`-preview_email(mig_alum= False,  
   other_alum		= False,
   previous_contact	= False,  
   personal_contact	= False)`: Returns an example email based on the flags provided. Used to spot check the email before sending.  

`-email_contact(CompanyContact)`: Creates an email to the provided contact. Returns a tuple that can be used with `send_mass_mail`.

## CorporateResourceGuide
A wrapper for a file for the TBP corporate resource guide. 

### Custom methods:
N/A

### Attributes:
**active**: A boolean field used to specify if this guide is active (used in the resume zips) or not.  
**name**: The name of the resource guide.   
**resource_guide**: The actual file itself. A pdf file field.


## CorporateTextField
Contains the text for the corporate page. Can select a section and add text for it so that  editing of html is not required. No new records should need be added, instead the existing ones can be edited so that there is one and only one entry per section type.

### Custom methods:
N/A

### Attributes:
**section**: A choice field that determines which block of text this is. Choices are
* `OP`: Corporate Involvement Opportunities
* `CT`: Contact Info  
* `OT`: Other  

**text**: A text field that contains the actual text for display (rendered using Markdown).   
