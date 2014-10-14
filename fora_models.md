# Functions
Helper functions not specific to a particular model.
`get_user_points`: Calculates the points associated with a particular user. This is based on the posts they've created, the number of up and down votes their posts have received, and the number of down votes they themselves have given. Currently the formula is: 2+ (number posts created)+ 2*(number up votes received) - (number of down votes received) - (number of down votes given)

# Models
The actual backbone of the forum system. 

Contains:  
1. `Forum`  
2. `ForumTread`  
3. `ForumMessage`  
4. `MessagePoint`  

## Forum
A high level grouping of threads. This is intended for grouping topics (New Initiatives Ideas, Meta, Long-Term Vision, etc.)

### Custom methods

`get_first_threads`: Gets the 9 most recent threads associated with the forum.

### Fields
**name**: The name for the forum

## ForumThread
A grouping of topics that would be a self contained discussion, so an individual NI topic (social events, service events, etc.)

### Custom methods
`get_root_message`: Each thread has a message that started it to which all subsequent messages are replies (or replies to those replies, or replies to those re...you get the idea). This method gets that first message (or `None` if the thread is somehow empty)

### Fields
**title**: The title that will show up in the sidebar to note the thread itself (this is generated from the root message title when it is created).  
**forum**: The forum that this thread belongs to  
**creator**: The member who created the thread by posting the original message.  
**time_created**: When it was created  
**hidden**: Whether or not this thread has been hidden by a moderator.  

## ForumMessage
An individual message within a thread

### Custom methods
`assemble_replies_helper`: A recursive function helper that flattens the tree of replies into a list with specified depth (for indentation)  
`assemble_replies`: Calls the helper function to assemble the replies. This is necessary so that the original call can be without arguments and thus valid from a template.  
`get_net_points`: Calculates the net points that a message has received through up and down votes  
`get_upvoters`: Gets the list of members who have upvoted the message (to prevent duplicates)  
`get_downvoters`: Gets the list of members who have downvoted the message (to prevent duplicates)  

### Fields
**title**: A title for the message  
**content**: The message body  
**forum_thread**: The thread the message is a part of  
**in_reply_to**: The message that this message is in reply to (None if it is the root message in the thread)   
**creator**: The poster of the message  
**time_created**: When the message was posted  
**last_modified**: When the message was last edited (as of 14 Oct, message editing not supported)  
**score**: Currently unused--**_DELETE_**  
**hidden**: Whether this post (and all replies) has been hidden by a moderator  

## MessagePoint
The result of up or down voting, used to keep track of who voted which way on which messages.

### Custom Methods
N/A

### Fields
**message**: The message that was voted on  
**user**: The member who did the voting  
**plus_point**: True if upvote, false otherwise