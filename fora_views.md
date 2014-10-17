# fora/views.py

## View Functions
`index`: the landing page for the fora. Shows the most recently created thread.

`view_thread`: Shows a particular thread (by thread_id) along with a form to submit a comment. (Must be a member and logged in to comment).
    
`create_thread`: User must be able to create a thread. If so it is done through the `add_comment` method.
    
`create_forum`: If the user has permissions to create a forum, this uses the generic form template to allow them to do so.

`hide_comment`: If the user has permissions to hide a comment (same as creating a forum, i.e. is a moderator). it hides the comment (the child comments will be hidden as a result even though they are not marked as such). If the message is the root message of a thread, this has the effect of hiding the entire thread.
  
`delete_forum`: Requires moderator permissions. The selected forum is deleted (actually deleted, not hidden).
   
`upvote_comment`: Ajax method which gives an upvote to the comment. This requires that the user be a logged-in member and not have upvoted already (**TODO**: Make it so users cannot upvote themselves). It then sends back html to update the up/down vote buttons and the message point counter.
   
`withdraw_upvote`: Ajax method which undoes giving an upvote to the comment. Basically just deletes any `MessagePoint`s that are positive and associated with the given comment. Sends back html to update the buttons and counter

`downvote_comment`: Ajax method which gives an downvote to the comment. Same as `upvote_comment` but for negative `MessagePoint`s. Also checks that a user has points to spend on a downvote and denies them if not.
   
`withdraw_downvote`: Ajax method which undoes giving an downvote to the comment. Same as `withdraw_upvote` for negative `MessagePoint`s.

`get_thread_page`: Ajax method that gets the threads associated with the given thread page for a forum. Each page has 9 threads. Sends back html to update the forward and back buttons appropriately.

`add_comment`: Adds a comment (`ForumMessage`) to a particular message in a thread, or possibly a new thread. Uses the generic_form template. If this is called from the `create_thread` method where the in_reply_to argument is set to `None` it will then create a new thread to associate the message with.