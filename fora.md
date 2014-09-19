# Fora/Forums
New in F14, this is a section of the website where members can ask/answer questions. Provide feedback and suggestions, vote on suggestions and the like. It is loosely modeled after MGoBlog in design and is relatively straightforward, allowing members to create threads, reply to threads/comments, allowing officers to create a new forum for grouping ideas. Additionally members may vote up/down comments.

While currently these features live under member resources, it should be viewed sort of as an almost stand-alone app. The exception is that the TBP Playground has been rolled into the forum and lives in the right sidebar.

Going forward, the app should perhaps be renamed TBP Playground as that is the broader title, though at present the majority of features support the forum functionality. 

The app contains these files that might be interacted with directly:
* [templates/fora](fora_templates)
* admin.py Typical admin class
* [models.py](fora_models)
* [views.py](fora_views)
* urls.py
* tests.py