# electees/models.py

Contains the model classes associated with the electeesmodule
## Utility functions
`electee_stopped_electing`: For a given electee profile, updates the necessary bits to have them removed from the electing process. Removes them from electee groups/teams, unsigns them up from future events, and doesn't list them with the electees anymore. The profile is retained in case they change their mind in the future, however.

`add_group_threshold_pts`: For the group/team, goes through all current, completed service and social events and tabulates if enough of the group was present to earn points in the electee competition.

## ElecteeGroup
An electee group/team. Links together the leaders, members, and other attributes.
### Custom methods:
`get_current_leaders`: A class method which gets all of the leaders for the groups for the current term  
`add_threshold_attendance_points`: Wrapper that calls `add_group_threshold_pts` for the given team.  
`sum_group_points`: Tallies up the group points from group events and saves the value into the point field.  
`get_points`: Adds up points and returns the value  
`get_ranking`: Determines the number of teams with more points than this one to get the team's ranking

### Fields:
**group_name**: The team's name  
**leaders**: M2M for the leader profiles  
**officers**: M2M for officer liaison profiles  
**members**: M2M for member profiles  
**points**: The number of points the team has (as of last tabulation)  
**term**: The `AcademicTerm` in which the team was active


## ElecteeGroupEvent
Used for keeping track of points for the competition. These objects tie together a group for what they are getting points for and if it is associated with a calendar event or not.

### Custom Methods
N/A

### Fields
**electee_group**: The group the event is for   
**description**: What the points are for  
**points**: How many points  
**related_event_id**: If the points are for threshold attendance at events, then store that event's id here.  
   
## ElecteeResourceType
Allows there to be a variety of categories of electee resources. Notes whether or not the one in question is a packet.

### Custom Methods
N/A

### Fields
**name**: The name of the type of resource    
**is_packet**: `True` if the resource type is a packet (compilation).  


## ElecteeResource
The actual electee resources whic display on the electee landing page.

### Custom Methods
N/A

### Fields
**resource_type**: A reference to the type of resource (`ElecteeResourceType`)  
**term**: The `AcademicTerm` for which the resource is used.  
**resource_file**: The actual resource itself (pdf file)


## EducationalBackgroundForm
Graduate student electees need to provide their educational history. This is that history.

### Custom Methods
N/A

### Fields
**degree_type**: The type of degree (MSE, BSE, PhD, etc.) currently being pursued (text field)  
**member**: The member (`MemberProfile`) that has the degree  
**term**: The `AcademicTerm` the form is filled out  

## BackgroundInstitution 
Within the educational background form, there are various degrees from potentially many institutions. This is the model for each of the previous degrees a person has earned.
### Custom Methods
N/A

### Fields
**form**: The `EducationalBackgroundForm` this is related to.  
**name**: The name of the institution the degree is from  
**degree_type**: The type of degree (BSE, Ph.D. etc) this is.  
**major**: The major that the degree was in  
**degree_start_date**: The date the degree pursuit began.    
**degree_end_date**: The date the degree was conferred.  

## SurveyPart
Each electee survey is comprised of multiple parts, each part has questions. This is the class that defines what constitutes a survey part.

### Custom Methods
N/A

### Fields
**title**: The name of the part  
**number_of_required_questions**: Surveys can require that x of y questions be answered within a particular part. This allows x to be specified. If all questions are required, simply leave this blank.  
**display_order**: The order the parts will be displayed in. Lower numbers are displayed first.  
**visibility**: Who can see the answers to the questions in a particular part. Choices:
* E: Other electees (and admins)  
* A: Any active member  
* M: Any active member or electee  
* R: Only admins
    
**instructions**: Any additional instructions for the part.
   
## SurveyQuestion
A question associated with a survey part. 

### Custom Methods
N/A

### Fields
**short_name**: A err short...name... for the question. Basically a title  
**text**: The actual question text  
**part**: The `SurveyPart` where the question belongs.  
**max_words**: The word limit (max) for the question. No minimum exists because electees can continue working on the survey in pieces.  
**display_order**: A way to specify the order in which questions are shown. Lower numbers first   
    
    
## SurveyAnswer
An electee's answer to a particular survey question.

### Custom Methods
N/A

### Fields
**term**: The `AcademicTerm` in which the answer was given  
**question**: The `SurveyQuestion` being answered  
**submitter**: The electee (`MemberProfile`) who answered the question.  
**answer**: The answer itself.  
    
##ElecteeInterviewSurvey
A semester's instantiation of the survey/questionnaire.

### Custom Methods
`check_if_electee_completed`: For the given electee (`MemberProfile`), goes through each part and sees if the electee filled out all of the required questions and if they filled out enough questions within each part

### Fields
**term**: The `AcademicTerm` for the survey  
**questions**: A listing of the questions used in a given term. This allows questions to be persisted but not necessarily used.  
**due_date**:The date the survey is due  
**instructions**: Any additional instructions for the survey as a whole  
             
## ElecteeInterviewFollowup 
A form for interviewers to fill out assessing how the interviewee did.
    RECOMMENDATION_CHOICES = (
        ('Y','Recommend'),
        ('M','Not Sure'),
        ('N','Do not recommend'),
    )
### Custom Methods
N/A

### Fields    
**language_barrier**: `True` if the electee had a language barrier  
**recommendation**: The recommendation given by the interviewer:  
* Y: Recommend  
* M: Not sure  
* N: Do not recommend  

**comments**: Optional comments  
**member**: The active member (`MemberProfile`) filling out the follow-up  
**interview**: The `InterviewShift` where the interview took place (this is where the electee is determined from)
    
## ElecteeProcessVisibility
A way to specify for a term additional visibility options for various parts of the electee process. Basically a bunch of true/false fields. Currently just for interview followups but may be expanded.

### Custom Methods
N/A

### Fields
**term**: The `AcademicTerm` the visibility is for  
**followups_visible**: `True` if followups should be visible to all actives