# corporate/models.py

Contains the model classes associated with the corporate module

_Up-to-date as of 19 Sept 2015 commit "Finished email companies widget"_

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
A Django model for keeping track of the corporate resource guide pdf.  

Instances of this class keep track of the currently used, and all previous versions, of the corporate resource guide. The active version of this guide is used in mass emails, in resume zip files, and in other corporate activities.


### Custom methods:
N/A

### Attributes:
**active**: Boolean Field. `True `if the resource guide object is the currently active one that should be included in emails and resume zip files.   
**name**:Character Field. Maximum Length: 64. The name of the resource guide. Used to create the file name in the email and the resume zips.    
**resource_guide**: PDF File Field. The pdf file that is the resource guide.  


## CorporateTextField
Allows customization of the corporate resources landing page.  

The Corporate landing page is broken up into sections where the text may be provided by the Corporate Relations Officer. These sections are provided in instances of this class. Only one instance of this model may exist for a particular section.  

The section "Other" is not used at this time and is reserved for future expansion.


### Custom methods:
N/A

### Attributes:
**section**: Choice Field. The section of the corporate relations landing page where the text belongs.
* `OP`: Corporate Involvement Opportunities
* `CT`: Contact Info  
* `OT`: Other  (Currently unused)

**text**: Text Field. The actual text for the section. Markdown format is used to get stylized text in pages. 

## EmploymentExperienceBase
Abstract Base Class consolidating the common attributes for different experience types.
### Attributes
**highest_degree**: Choice Field. The highest degree held by the reviewer.  
* `N`: None  
* `B`: Bachelors  
* `M`: Masters  
* `D`: Doctorate  

**region**: Choice Field (Northeast, Northwest, Southeast, Midwest, Southwest, International). The region where the job/offer was located.
* `NE`: Northeast  
* `NW`: Northwest  
* `SE`: Southeast  
* `MW`: Midwest  
* `SW`: Southwest  
* `IN`: International  

**job_type**: A reference to a `JobType `object. The type of job the experience was for.  
**company**: A reference to a `Company `object. The company the experience was for.  
**major**: A reference to a [[Major|mig_main_models]] object. The major of the reviewer.  
**commentary**: Text Field. The commentary associated with the review (optional).  

### Custom Methods
None.
    

## Interview
An interview review provided for the internal 'glass door'.  

Contains information on the format of the interview and also on how it went.

### Attributes
**company**: Reference to `Company `object. The company the interview was for.  
**experience**: A choice field. Overall the interview was    
* `+`: Positive  
* `N`: Neutral  
* `-`: Negative  

**difficulty**: A choice field. The interview was 
* `1`: 1 Easy  
* `2`: 2  
* `3`: 3 Average Difficulty  
* `4`: 4  
* `5`: 5 Hard
  
**outcome**: A choice field. (optional) The result of the interview was
* `N`: Not Offered  
* `D`: Declined Offer  
* `A`: 3 Accepted Offer 

**how_connected**: A choice field. How the interviewee applied or got the interview 
* `STCF`: SWE/TBP Career Fair  
* `OCF`: Other Career Fair  
* `WEB`: Online Only
* `P`: Personal Contact
* `INT`: Internship/Co-op Conversion

**interview_form**: A choice field. How the interview was conducted {phone, 1:1, panel, group}.
* `F`: Phone  
* `1`: One-on-one  
* `P`: Panel  
* `G`: Group  

**interview_type**: A choice field. What type of interview 
* `B`: Behavioral  
* `T`: Technical    
* `+`: Both  
* `O`: Other  

**job_title**: Character field. Maximum length 256. The title of the job being applied for.  
**location**: A choice field. Where the interview took place 
* `P`: Phone  
* `S`: On-site  
* `C`: On-campus  
* `O`: Other  

**job_type**: Reference to `JobType `object. The type of job being interviewed for.  
**comments**: Text Field. Any comments about the process (optional).

### Custom Methods 
> (UNDER CONSTRUCTION)  
`+get_company_interview_experience(Company, job_type=None)`: Returns a 3-tuple with the number of experience ratings (Positive, Neutral, Negative) for a particular company. If job_type is specified, only the Interview objects for that `JobType` are considered. If the query is empty or the number of ratings is less than _3_, it returns `None`.  
>
`+get_company_interview_difficulty(Company, job_type=None)`: Returns the average difficulty of interviews for a particular company. If `job_type `is specified, only the `Interview `objects for that `JobType` are considered. If the query is empty or the number of reviews is less than _3_, it returns `None`.  
>
`+get_company_interview_outcomes(Company, job_type=None)`: Returns a 3-tuple with the number of outcomes (Not offered, Declined offer, Accepted Offer) for a particular company. If `job_type `is specified, only the `Interview` objects for that `JobType `are considered. If the query is empty or the number of reviews is less than _3_, it returns `None`.  
>
`+get_company_interviews(Company, job_type=None)`: Returns a queryset of `Interview `objects for a particular company. If `job_type `is specified, only the `Interview `objects for that `JobType `are considered. If the query is empty or the number of reviews is less than _3_, it returns `None`.  

## InterviewQuestion
###Attributes
**job_type**: A reference to a `JobType `object. The type of job the interview question was for.  
**company**: A reference to a `Company `object. The company the interview was for.
**question**: Text Field. The question asked.  
**question_type**: Choice Field. The type of question asked.  
* `B`: Behavioral  
* `T`: Technical 
* `O`: Both/Other  

### Custom Methods  
> (UNDER CONSTRUCTION)  
`+get_questions(**kwargs)`: Returns a queryset of `InterviewQuestions `for the particular `Company`, question type, and/or `JobType`.  

## JobExperience
Subclass of `EmploymentExperienceBase`
### Attributes
**years**: `PositiveSmallIntegerField`. If the review is for an internship then the years in school, if for a full-time, then the years at the company at time of review submission.  
**overall_rating**: Choice Field (Positive, Neutral, Negative). A trinary rating of the company experience.  
* `+`: Positive   
* `N`: Neutral    
* `-`: Negative  

###Methods
> (UNDER CONSTRUCTION)  
`+get_company_rating(Company,**kwargs)`: Returns a 3-tuple with the number of ratings (Positive, Neutral, Negative) for a particular `Company `and the provided filtering options in kwargs. If the query is empty or the number of reviews is less than _3_, it returns `None`.  
>
`+get_company_comments(Company, **kwargs)`: Returns a value queryset of the `JobExperience `objects submitted for a particular company and the provided filtering options. If the query is empty or the number of reviews is less than _3_, it returns `None`. Additionally, for each object returned, it attempts to include as much information as possible. It adds attributes until the combination of attributes, if searched would result in too small a sample (fewer than _3 _results). It adds attributes in the order: `job_type`, `major`, `highest_degree`, `years`, `region`.

## JobField
These represent the different industries a company may be part of. This is mostly defined by how other models interact with it.
### Attributes
**name**: Character Field. Maximum Length: 256. Represents the name of the industry (Energy, Automotive, Medical Device, etc.).  
**majors**: Multiple reference to [[Major|mig_main_models]] object. The majors ordinarily hired in the industry.  

### Custom Methods
None.


## JobType
These will be created outside of the website work flow and will be predefined to include internships, co-ops, leadership development programs/rotational programs (e.g. Edison, WERLD, FCG), contract/agency, direct hire (default full-time).

### Attributes
**name**: Character Field. Maximum Length 256. The name of the job type.  
**is_full_time**: Boolean Field. True if the job is full time, false if it is temporary (internship, etc.)  

### Custom Methods
None.


## MemberContact
Subclass of `CompanyContact`. Overrides the instance methods to work with [[MemberProfile|mig_main_model]]s.

### Attributes
**member**: Reference to [[MemberProfile|mig_main_model]] object. The member profile of this contact.  

### Custom Methods
None other than interface implementation.


## NonMemberContact
Subclass of `CompanyContact`. Overrides the instance methods to work without [[MemberProfile|mig_main_model]]s.

### Attributes
**name**: Character Field. Maximum Length 256. The full name of the contact.  
**email**: Email Field. The email of the contact (optional).  
**phone**: US Phone number field. The phone number of the contact (optional).  
**short_bio**: Text Field. The bio of the contact (optional).  
**Initiating_chapter**: Reference to [[TBPChapter|mig_main_model]] object (optional). The chapter the contact was initiated in if a member at another chapter.  

### Custom Methods
None other than interface implementation.


## OfferDetails
Subclass of `EmploymentExperienceBase`
### Attributes
**salary**: `SmallPositiveIntegerField`. The offer’s starting monthly salary (USD).  
**number_of_vacation_days**: `SmallPositiveIntegerField`. The number of yearly vacation days included with the offer, do not include sick/personal business days unless they can be freely used for vacation.  
**signing_bonus**: `SmallPositiveIntegerField`. The offer’s one time signing bonus (USD).  

### Custom Methods
> (UNDER CONSTRUCTION)   
`+get_salary_data(**kwargs)`
Returns a dictionary with statistical data on salary, vacation days, and signing bonus for the given query (`Company`, `Major`, etc.). If the query is empty or the number of reviews is less than _3_, it returns None. The dictionary entries are `avg_salary`, `avg_number_of_vacation_days`, `min_signing_bonus`, `max_salary`, etc. 