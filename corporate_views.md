# corporate/views.py

## Helper Functions
`compile_resumes`: Copies member resumes into the appropriate folder structure for creating the zip files (**TODO:** Move this and the following to models or utility or something)
    
`update_resume_zips`: Compiles the resumes and creates the zip files.(**TODO:** Move this and the previous to models or utility or something)
    
## View functions
`index`: Corporate landing page. Shows the corporate involvement text.
      
`resumes`: Secondary external page from corporate. Allows downloading the resume zip files.
    
`update_corporate_page`: Leverages `generic_formset.html` to update the content of the corporate page.

`update_resource_guide`: Leverages `generic_form.html` to update the resource guide which is included in the resume zips.
   