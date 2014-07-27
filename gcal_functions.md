# Google Calendar Functions (gcal_functions.py)

The functions in here are for use in establishing authorization to interact with tbp.mi.g's google calendars. They are used in support of the various CalendarEvent methods, and should not, in general, be used directly. Should updating be needed a brief overview of the methods and their purpose is presented here.

- `initialize_gcal`: 
    _Use_: Starts the OAuth authorization chain. This function would be called from a view function and will redirect the page to a page where the user can authorize the website for use with the google calendars.
    _Inputs_: None
    _Outputs_: An HTTP redirect to the appropriate authorizatino page.