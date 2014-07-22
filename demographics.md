# Demographics Tracking

The mig_main/demographics.py file is a set of utility functions used for calculating various aggregated member data. Some examples would be to get the distribution of majors of a particular initiating class or to get the distribution of shirt sizes among active members.



## Functions
### Inputs:
All functions share the following optional keyword arguments:

* **init_term**: (default:`None`) used to specify if the members involved in the query should be restricted to a particular initiation term. This can either by None in which case no filtering on initiation term is done, or it may be an AcademicTerm instance in which case only members who initiated in that term will be included. If a value other than `none` is set, the query will only consider members who iniated at MI-G.
* **include_electees**: (default:`True`) whether electees should be included in the query.
* **include_stopped_electing**: (default:`False`) used to specify if those who are flagged as electees that stopped electing before initiating should be included. 
* **include_actives**: (default:`True`) whether actives should be included in the query.
* **include_ugrads**: (default:`True`) whether undergraduates should be included in the query.
* **include_grads**: (default:`True`) whether graduate students should be included in the query.
* **include_alums**: (default:`False`) whether alumni should be included in the query.
* **only_around**: (default:`False`) if true, only those who received at least one item of progress in either the current term or the previous full term (not including summer) will be included.
* **only_active**: (default:`False`) if true only those who received active status in the current or previous full term will be included.
* **only_da**: (default:`False`) if true only those who received distinguished active status in the current or previous full term will be included.
* **only_pa**: (default:`False`) if true only those who received prestigious active status in the current or previous full term will be included.

### Outputs:
All functions except `get_members` and `get_distribution` output a list of dictionaries with the following keys:
* _name_: the name of the item/paramter that the distribution is over
* _num\_members_: the number of members assocated with that parameter

Some functions (major and shirt size) output a list of dictionaries that also includes the key:
* _acronym_: the acronym assocated with the given name


### Function descriptions
The following are convenience/helper functions:
* `get_members`: Gets the list of members associated with the specified queries. 
* `get_distribution` (mandatory positional argument:cls): A convenience function for when the distribution is trivially over another model. An example would be the major distribution, which tabulates the distribution of members over the possible majors. Takes the class associated with the model as the first argument.

`get_members` and `get_distribution` should not be used directly but should be wrapped by a distribution generating function.

The following are the functions that follow the "API" for the demographics querying:
* `get_major_distribution`: Gets the number of members (per the query) with each major.
* `get_gender_distribution`: Gets the number of members (per the query) who listed each gender.
* `get_alum_mail_pref_distribution`: Gets the number of members (per the query) who indicated each possible alumni mail frequency preference.
* `get_meeting_interest_distribution`: Gets the number of members (per the query) that would/wouldn't want to speak at a meeting.
* `get_status_distribution`: Gets the number of members (per the query) with each status (Active/Electee).
* `get_standing_distribution`: Gets the number of members (per the query) with each standing (Undergraduate,Graduate,Alumni).
* `get_distinction_distribution` (optional argument:`term`): Gets the number of members (per the query) who have achieved each distinction at least once. If a term is specified the query will be restricted so that only distinctions earned in the given semester are considered
* `get_event_led_distribution` (optional argument:`term`): Gets the number of members (per the query) who have led (and not led) an event at least once. If a term is specified the query will be restricted so that only events led in the given semester are considered
* `get_was_officer_distribution` (optional argument:`term`): Gets the number of members (per the query) who have been (and not been) an officer at least once. If a term is specified the query will be restricted so that only officers for the given semester are considered
* `get_shirt_size_distribution`: Gets the number of members (per the query) for each standing shirt size.
* `get_init_chapter_distribution`: Gets the number of members (per the query) who initated at each chapter.
* `get_year_when_join_distribution`: Gets the number of members (per the query) who have the given number of terms (including summer) between when the initiated and when they (expect to) graduate. This serves as a proxy for determining the class standing at the time of initiation, but to project to class standing is only possible as a rough estimate, since there is no good way of accounting for people graduating early or late. Further, once they are listed as alums it isn't possible to determine which type of degree they 
worked towards in most cases.
