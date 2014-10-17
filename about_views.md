# about/views.py
`index`: The landing page for the about section. Has some overview text (static) and a photo slideshow determined by the records in the AboutSlideShowPhoto table.
       https://github.com/tbpmig/mig-website/wiki/_new
`eligibility`: The joining page. The name eligibility is a backwards compatibility to the old name of the page. Unfortunately changing the view names is a big hassle as all the links throughout the website are kind of based on those. Shows text determined by the JoiningTextField table and a static photo that desperately needs updating (**TODO**).
    
`update_about_photos`: Standard form view based on the generic_formset and the `AboutPhotoForm`. Used to update the photos in the about landing page.

`update_joining_page`: Standard form view based on the generic_formset and the `JoiningTextForm`. Used to update the text in the joining page.
   
`leadership`: Shows the leadership page for the current term. Convenience function so that /leadership/ goes somewhere meaningful. Calls `leadership_for_term`.
   
`leadership_for_term`: Shows the officers for the specified term. The packing logic that assembles officers into teams for display is contained in the `pack_officers_for_term` function.

`officer`: Ajax method that returns the html for an individual officer profile. Referred by the officer id.

`bylaws`: Shows the active governing documents of the chapter.