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
  
`complete_survey_for_term`: Shows a page for the user to complete (or update) the survey/questionnaire for the specified `AcademicTerm`. Enforces the restrictions like word count and all that.

`complete_survey`: A helper function that calls `complete_survey_for_term` for the current term. 

`complete_interview_followup`: If the user is able to follow up on the given `InterviewShift` they are shown a page where they can do so. Otherwise they get bounced. This allows editing of previous answers.
  
    
`view_interview_follow_up`: Shows a detail view of the follow up for a given interviewer/interviewee pair.
   
`view_my_interview_forms`: Shows the user the interview follow-ups that they can fill out.
    
`edit_electee_process_visibility`: Allows the admins/VPs to change what electee process settings are visible to everyone. These are stored in `ElecteeProcessVisibility` and currently just handle the interview follow-ups.
    
    
`view_interview_follow_up_table`: Shows a table of all of the interview follow-ups for a particular semester. Color codes the cells based on whether that interviewer gave that electee a recommendation or not.

    context_dict.update(get_common_context(request))
    context_dict.update(get_permissions(request.user))
    context = RequestContext(request, context_dict)
    return HttpResponse(template.render(context))    