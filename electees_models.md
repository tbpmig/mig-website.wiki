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


**TODO**: Continue here

## ElecteeGroupEvent
Used for keeping track of points for the competition. These objects tie together a group for what they are getting points for and if it is associated with a calendar event or not.

### Custom Methods
N/A

### Fields
**electee_group**: The group the event is for   
**description**: What the points are for  
**points**: How many points  
**related_event_id**: If the points are for threshold attendance at events, then store that event's id here.  
   
class ElecteeResourceType(models.Model):
    name = models.CharField(max_length = 128)
    is_packet = models.BooleanField(default=False)

    def __unicode__(self):
        return self.name

class ElecteeResource(models.Model):
    resource_type = models.ForeignKey(ElecteeResourceType)
    term = models.ForeignKey('mig_main.AcademicTerm')

    resource_file          = ContentTypeRestrictedFileField(
        upload_to='electee_resources',
        content_types=pdf_types,
        max_upload_size=104857600,
        blank=False
    )

    def __unicode__(self):
        return str(self.resource_type)+' for '+str(self.term)

class EducationalBackgroundForm(models.Model):
    degree_type=models.CharField(max_length = 16)
    member = models.ForeignKey('mig_main.MemberProfile')
    term = models.ForeignKey('mig_main.AcademicTerm')

class BackgroundInstitution(models.Model):
    form = models.ForeignKey(EducationalBackgroundForm)
    name = models.CharField(max_length=128,verbose_name='Institution Name')
    degree_type = models.CharField(max_length = 16)
    major = models.CharField(max_length = 128)
    degree_start_date = models.DateField()
    degree_end_date = models.DateField()

class SurveyPart(models.Model):
    VISIBILITY_OPTIONS = (
        ('E','Fellow Electees'),
        ('A','Active Members'),
        ('M','All Members'),
        ('R','Only Admins/VPs'),
    )
    title = models.CharField(max_length=128)
    number_of_required_questions = models.PositiveSmallIntegerField(blank=True,null=True)
    display_order = models.PositiveSmallIntegerField(default=1)
    visibility = models.CharField(max_length=1,choices=VISIBILITY_OPTIONS, default='R')
    instructions = models.TextField(blank=True,null=True)
    def __unicode__(self):
        return self.title
    def __gt__(self,part2):
        if not hasattr(part2,'display_order') or not hasattr(part2,'id'):
            return True
        if self.display_order > part2.display_order:
            return True
        if (self.display_order == part2.display_order) and self.id > part2.id:
            return True
        return False
    
    def __lt__(self,part2):
        if not hasattr(part2,'display_order') or not hasattr(part2,'id'):
            return False
        if self.display_order < part2.display_order:
            return True
        if (self.display_order == part2.display_order) and self.id < part2.id:
            return True
        return False
    def __le__(self,part2):
        return not self > part2
    def __ge__(self,part2):
        return not self < part2
class SurveyQuestion(models.Model):
    short_name = models.CharField(max_length=64)
    text = models.TextField()
    part = models.ForeignKey(SurveyPart)
    max_words = models.PositiveSmallIntegerField(blank=True,null=True)
    display_order = models.PositiveSmallIntegerField(default=1)
    
    def __unicode__(self):
        return self.short_name+'('+unicode(self.part)+')'
        
class SurveyAnswer(models.Model):
    term = models.ForeignKey('mig_main.AcademicTerm')
    question = models.ForeignKey(SurveyQuestion)
    submitter = models.ForeignKey('mig_main.MemberProfile')
    answer = models.TextField()
    
    def __unicode__(self):
        return self.submitter.uniqname+'\'s answer to '+unicode(self.question)
        
class ElecteeInterviewSurvey(models.Model):
    term = models.ForeignKey('mig_main.AcademicTerm')
    questions= models.ManyToManyField(SurveyQuestion)
    due_date = models.DateField()
    instructions = models.TextField(blank=True,null=True)
    def __unicode__(self):
        return 'Electee Survey for '+unicode(self.term)
       
    def check_if_electee_completed(self,electee):
        parts = SurveyPart.objects.filter(surveyquestion__in=self.questions.all()).distinct()
        completed = True
        for part in parts:
            num_req = part.number_of_required_questions
            part_answers = SurveyAnswer.objects.filter(submitter=electee,term=self.term,question__part=part).count()
            if (not num_req is None) and part_answers < num_req:
                return False
        if not electee.resume:
            return False
        return True
        
class ElecteeInterviewFollowup(models.Model):
    RECOMMENDATION_CHOICES = (
        ('Y','Recommend'),
        ('M','Not Sure'),
        ('N','Do not recommend'),
    )
    
    language_barrier = models.BooleanField(default=False)
    recommendation = models.CharField(max_length=1,choices=RECOMMENDATION_CHOICES)
    comments = models.TextField(blank=True)
    member =models.ForeignKey('mig_main.MemberProfile')
    interview = models.ForeignKey('event_cal.InterviewShift')
    
class ElecteeProcessVisibility(models.Model):
    term = models.ForeignKey('mig_main.AcademicTerm',unique=True)
    followups_visible = models.BooleanField(default=False)