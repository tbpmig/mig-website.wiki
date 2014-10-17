# about/templates/about
This folder contains the templates for the about section. Details about each template follow.

`about.html`: the landing page in the about section. Contains the text (static) and photos (determined by the relevant table) for the page.

`base_about.html`: The base html file that the other files extend. Fills in the second-level navigation bar.

`bylaws.html': Simple html file which has description of the governing documents and links to all the active ones.

`eligibility.html`: The joining page. Displays information about eligibility requirements and electee requirements. Has one photo (static) showing the (old) electee trophy.

`leadership.html`: Shows officers for a given term. Assembles the officers and chairs into teams and shows the profile for each. Does the same for advisors. The individual profiles are actually populated through ajax. (**TODO**: Show committees).



`officer.html`: The html template for the officer/chair/advisor profiles.