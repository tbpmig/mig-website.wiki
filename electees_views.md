# electees/views.py

## Helper Functions
`compile_electee_resumes`: Like in the corporate section, this compiles all the resumes from electees into a folder to be zipped.
   
`update_electee_resume_zips`: Zips the folder created above.
    
`can_submit_background_form`: A helper function that determines if the current user can submit a background form.
  
## View Functions
`view_electee_groups`: The landing page for the electee section. Shows the team standings and the electee resources. If the user has appropriate permissions also shows additional buttons to complete, view, or edit parts of the electee process.
    
`edit_electee_groups`: Allows a means by which the electee groups are initially created and the leaders are assigned.
   
`edit_electee_group_membership`: A drag-and-drop page where the electee group membership is set or updated
    
`edit_electee_group_points`: An interface where the VP (or similar) can add electee group points for things like bent-polishing or extra group meetings, things like threshold attendance at events are handled automatically.
   
`submit_background_form`: Grad electees are required to submit an educational background form for nationals. This page allows them to do that.
  
`edit_electee_resources`: Where the VP, et al. can edit or add electee resources (files) for the current semester.
    
`manage_survey`: The landing page for editing the semester's survey/questionnaire.
    
`edit_survey_for_term`: Where the meta data for the survey can be edited. Mostly just due date and instructions.
    
`edit_survey`: Convenience view to `edit_survey_for_term` for the current term.
    
`edit_survey_parts`: Where the parts of the survey (`SurveyPart`: name, number of required questions, instructions) can be edited.
       
`edit_survey_questions`: Where `SurveyQuestion`s can be added/edited
    
`add_survey_questions_for_term`: Existing `SurveyQuestion` records/objects can be added to the survey for the given term.
    
`add_survey_questions`:Convenience view to `add_survey_questions_for_term` for current term
    
    
`preview_survey_for_term`: Previews a given semester's survey. **Likely obsolete**
       
`preview_survey`:Previews this semester's survey. **Likely obsolete**
  
def complete_survey_for_term(request,term_id):
    if not Permissions.can_complete_electee_survey(request.user):
        request.session['error_message']='You are not authorized to preview the electee survey.'
        return redirect('electees:view_electee_groups')
        
    term = get_object_or_404(AcademicTerm,id=term_id)
    current_surveys = ElecteeInterviewSurvey.objects.filter(term = term)
    submitter=request.user.userprofile.memberprofile
    if current_surveys.exists():
        current_survey=current_surveys[0]
        existed=True
    else:
        raise Http404
    questions = current_survey.questions.all()
    if request.method =='POST':
        form = ElecteeSurveyForm(request.POST,questions=questions)
        if form.is_valid():
            print form.cleaned_data
            for (question, answer) in form.get_answers():

                existing_answer = SurveyAnswer.objects.filter(term=term,submitter=submitter,question=question)
                if existing_answer.exists():
                    old_answer = existing_answer[0]
                    if len(answer):
                        old_answer.answer=answer
                        old_answer.save()
                    else:
                        existing_answer.delete()
                    
                else:
                    if len(answer):
                        new_answer = SurveyAnswer(term=term,submitter=submitter,answer=answer,question=question)
                        new_answer.save()
            request.session['success_message']='Electee survey updated successfully'
            return redirect('electees:view_electee_groups')
        else:
            request.session['error_message']='Form is invalid. Please correct the noted errors.'
    else:
        answers = SurveyAnswer.objects.filter(submitter=submitter,term=term,question__in=questions).distinct()
        form = ElecteeSurveyForm(questions=questions,answers=answers)
    template = loader.get_template('electees/complete_survey.html')
    
    context_dict = {
        'real_form':True,
        'form':form,
        'survey':current_survey,
        'questions':questions,
    }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context)) 
    
def complete_survey(request):
    return redirect('electees:complete_survey_for_term',AcademicTerm.get_current_term().id)

def complete_interview_followup(request,interview_id):
    interview = get_object_or_404(InterviewShift,id=interview_id)
    if not interview.user_can_followup(request.user):
        request.session['error_message']='Only interviewers may submit evaluations and only after the interview has started'
        return get_previous_page(request,alternate='electees:view_electee_groups')
    profile=request.user.userprofile.memberprofile
    previous_followup=ElecteeInterviewFollowup.objects.filter(interview=interview, member=profile)
    prefix='followup'
    if previous_followup.exists():
        verb = 'Update' 
        form = InterviewFollowupForm(request.POST or None, prefix=prefix,instance=previous_followup[0])
    else:
        verb='Add'
        blank_form = ElecteeInterviewFollowup(interview=interview, member=profile)
        form = InterviewFollowupForm(request.POST or None,prefix=prefix,instance=blank_form)
    if request.method =='POST':
        if form.is_valid():
            form.save()
            request.session['success_message']='Electee interview followup updated successfully'
            return get_previous_page(request,alternate='electees:view_electee_groups')
        else:
            request.session['error_message']='Form is invalid. Please correct the noted errors.'

    template = loader.get_template('generic_form.html')
    help_text = r'''YOUR EVALUATION HERE IS ONE OF THE MOST IMPORTANT CRITERIA PERMITTING THE ELECTEE TO CONTINUE THE ELECTING PROCESS.

**Recommend**: You are confident that the electee has demonstrated exemplary character and would be a great member of Tau Beta Pi
**Not Sure**: This should only be selected in the extreme case, in which even after the interview you  still have absolutely no idea whether or not the electee would be a good candidate.
We trust your judgment as TBP members, so please make a decision (Recommend or Not) if at all possible. Please explain this choice *in detail* so that we can better understand your decision.
**Do Not Recommend**: You are confident that the electee does not demonstrate exemplary character and would not be a good member of Tau Beta Pi. Please explain this choice *in detail* so that we can better understand your decision.

Remember the [eligibility code of the association](http://www.tbp.org/off/eligCode.cfm), particularly that "the fact that people may not have shown unselfish activity to an appreciable degree throughout their courses of study is no infallible indication that they would not if the opportunity offered."

###Submission of this form constitutes your signature that the information contained herein is an accurate representation of the interview conducted.
'''
        
    context_dict = {
        'form':form,
        'prefix':prefix,
        'has_files':False,
        'submit_name':verb+' Interview Followup',
        'form_title':verb+' Submit Interview Followup for Electee: '+','.join([unicode(user_profile) for user_profile in interview.interviewee_shift.attendees.all()])+'---'+interview.interviewee_shift.event.name[:-10],
        'help_text':help_text,
        'base':'electees/base_electees.html',
        'back_button':{'link':reverse('electees:view_electee_groups'),'text':'To Electee Resources'},
        }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))
    
def view_interview_follow_up(request,follow_up_id):
    follow_up = get_object_or_404(ElecteeInterviewFollowup,id=follow_up_id)
    if not Permissions.can_see_follow_up(request.user):
        request.session['error_message']='You are not authorized to view this followup'
        return get_previous_page(request,alternate='electees:view_electee_groups')
    template = loader.get_template('electees/interview_followup.html')
    
    context_dict = {
        'follow_up':follow_up,
        'base':'electees/base_electees.html',
        }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))

def view_my_interview_forms(request):
    if not user_is_member(request.user) or not request.user.userprofile.memberprofile.status.name=='Active':
        request.session['error_message']='Only active members can fill out interview followups'
        return get_previous_page(request,alternate='electees:view_electee_groups')
    userprofile =request.user.userprofile
    my_interviews = InterviewShift.objects.filter(term=AcademicTerm.get_current_term(),interviewer_shift__attendees__in=[userprofile]).exclude(interviewee_shift__attendees=None)
    unpacked_interviews =[]
    for interview in my_interviews:
        unpacked_interviews.append({'interview':interview,'enabled':interview.user_can_followup(request.user),'completed':ElecteeInterviewFollowup.objects.filter(interview=interview,member=userprofile.memberprofile).exists()})
    template = loader.get_template('electees/interview_forms.html')  
    context_dict = {
        'interviews':unpacked_interviews,
        'back_button':{'link':reverse('electees:view_electee_groups'),'text':'To Electee Resources'},
        }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))
    
def view_interview_pairings(request):
    if not Permissions.can_view_interview_pairings(request.user):
        request.session['error_message']='You are not authorized to view interview state'
        return get_previous_page(request,alternate='member_resources:index')
        
    interview_shifts = InterviewShift.objects.filter(term=AcademicTerm.get_current_term()).order_by('interviewer_shift__start_time')
    template = loader.get_template('electees/view_interviews.html')
    context_dict ={
        'interviews':interview_shifts,
        'subnav':'misc_reqs',
        'base':'member_resources/base_member_resources.html',
        'can_view_follow_ups':Permissions.can_see_follow_up(request.user),
        }
    context_dict.update(get_permissions(request.user))
    context_dict.update(get_common_context(request))
    context = RequestContext(request,context_dict )
    return HttpResponse(template.render(context))

def edit_electee_process_visibility(request):
    if not Permissions.can_manage_electee_progress(request.user):
        request.session['error_message']='You are not authorized to edit the electee process visibility settings.'
        return redirect('electees:view_electee_groups')
    current_vis = ElecteeProcessVisibility.objects.get_or_create(term=AcademicTerm.get_current_term())
    VisibilityForm = modelform_factory(ElecteeProcessVisibility,exclude=['term'])
    prefix='visibility'
    form = VisibilityForm(request.POST or None ,prefix=prefix,instance=current_vis[0])
    if request.method =='POST':
        if form.is_valid():
            form.save()
            request.session['success_message']='Electee settings updated successfully'
            return redirect('electees:manage_survey')
        else:
            request.session['error_message']='Form is invalid. Please correct the noted errors.'

    template = loader.get_template('generic_form.html')
    context_dict = {
        'form':form,
        'prefix':prefix,
        'has_files':False,
        'submit_name':'Update Visibility Settings',
        'form_title':'Update Electee Visibility Settings for %s'%(unicode(AcademicTerm.get_current_term())),
        'help_text':'Change whether certain electee items are visible to all actives.',
        'base':'electees/base_electees.html',
        'back_button':{'link':reverse('electees:manage_survey'),'text':'To Survey Manager'},
        }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))  
    
def view_interview_follow_up_table(request):
    if not Permissions.can_see_follow_up(request.user):
        request.session['error_message']='You are not authorized to view followups'
        return get_previous_page(request,alternate='electees:view_electee_groups')
    electees = MemberProfile.get_electees()
    electee_data = []
    num_followups=0
    for electee in electees:
        follow_ups = ElecteeInterviewFollowup.objects.filter(interview__interviewee_shift__attendees=electee)
        num_followups=follow_ups.count() if follow_ups.count()>num_followups else num_followups
        electee_data.append({'electee':electee,'followups':follow_ups})
    template = loader.get_template('electees/interview_followup_table.html')
    interviewer_headers = ['Interviewer %d'%count for count in range(1,num_followups+1)]
    context_dict = {
        'interviewer_headers':interviewer_headers,
        'electees':electee_data,
        'base':'electees/base_electees.html',
        }
    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))    