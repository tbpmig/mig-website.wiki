# Functions
Helper functions not specific to a particular model.
** `get_user_points` **
Calculates the points associated with a particular user. This is based on the posts they've created, the number of up and down votes their posts have received, and the number of down votes they themselves have given. Currently the formula is: 2+ (number posts created)+ 2*(number up votes received) - (number of down votes received) - (number of down votes given)

# Models
The actual backbone of the forum system

## Forum
A high level grouping of threads. This is intended for grouping topics (New Initiatives Ideas, Meta, Long-Term Vision, etc.)

### Custom methods

`get_first_threads`
Gets the 9 most recent threads associated with the forum.

### Fields
**name**: The name for the forum

## ForumThread
A grouping of topics that would be a self contained discussion, so an individual NI topic (social events, service events, etc.)

### Custom methods
`get_root_message`
Each thread has a message that started it to which all subsequent messages are replies (or replies to those replies, or replies to those re...you get the idea). This method gets that first message (or `None` if the thread is somehow empty)

### Fields
**title**: The title that will show up in the sidebar to note the thread itself (this is generated from the root message title when it is created).  
**forum**: The forum that this thread belongs to  
**creator**: The member who created the thread by posting the original message.  
**time_created**: When it was created  
**hidden**: Whether or not this thread has been hidden by a moderator.  
