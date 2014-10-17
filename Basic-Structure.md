# Basic Structure
The website's is built out of a single django project with multiple apps. 

## Functionality consistent across apps
There are a number of project standards which are consistent across the various apps.
* **[[Common views features]]**: Logic that is the same regardless of app

## Specific apps
The project is known as "migweb" while the apps are

* **[about](about)**: Contains code relating to the presentation of the About section of the website. The only models are used for presentation of pictures/text in the section.
* **[[corporate]]**: Contains code relating to the Corporate section. Has models for text presentation as well as the corporate resource guide included in resume book
* **[[electees]]**: Contains code relating to the Electees subsection of the Members section. Contains models for electee groups and resources.
* **[[elections]]**: Contains code relating to officer elections (and the Elections subsection of the members section). Contains models for elections and nominations (not currently used for voting).
* **[[event_cal]]**: Contains code relating to the Calendar section. Contains models for events, google calendars, carpools, event photos, etc.
* **[[fora]]**: Contains code relating to interactive fora. An area where members can pose/answer questions give suggestions about TBP, etc.
* **[[history]]**: Contains code relating to the Publications section and general history tracking for the organization. Contains models for officer terms, articles, member distinctions, governing documents, project reports, etc.)
* **[[member_resources]]**: Contains code relating to the Members section. Easily the largest section in terms of pages/views. Contains minimal models: for lists of members (enabling profile creation) and lists of project leaders (enabling associated permissions).
* **[[mig_main]]**: Contains the code for most of the core and miscellaneous models, such as academic terms, TBP chapters, user/member profiles, officer positions, majors, etc. No associated webpages
* **[[outreach]]**: Mostly code for the Outreach section of the website. Most models are in support of that, also contains models for MindSET module resources and for submitting tutoring hours.
* **[[requirements]]**: Contains code relating to member requirements and progress tracking. Also semester types. No associated webpages.

In addition, the root project folder is structured much like an app and is [[migweb]].
