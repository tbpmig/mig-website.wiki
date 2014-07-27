# Google Calendar Functions (gcal_functions.py)

The functions in here are for use in establishing authorization to interact with tbp.mi.g's google calendars. They are used in support of the various CalendarEvent methods, and should not, in general, be used directly. Should updating be needed a brief overview of the methods and their purpose is presented here.

## Functions

- `initialize_gcal`: 
   - Starts the OAuth authorization chain. This function would be called from a view function and will redirect the page to a page where the user can authorize the website for use with the google calendars.
   - _Inputs_: None
   - _Outputs_: An HTTP redirect to the appropriate authorization page.
- `process_auth`:
   - The second step in the authorization chain. After the first step finished, a code was passed back to the website from google. This function exchanges that code for credentials, including a refresh token that can be used to get credentials without further authorization. It stores the credentials and returns them to the caller.
   - _Inputs_: `code` The code from google.
   - _Outputs_: The credentials gotten in the exchange.
- `get_credentials`: 
   - Retrieves the locally stored credentials used to interact with the google calendars. If the credentials are invalid or expired, it will automatically get a new set using the refresh token and store them locally.
   - _Inputs_: None
   - _Outputs_: The credentials object.
 
- `get_authorized_http`: 
   - Creates an httplib2.Http object to handle the http requests sent to google. Authorizes it with the given credentials. If the credentials are not valid, returns `None`.
   - _Inputs_: `credentials` The credentials object
   - _Outputs_: The authorized Http object or `None` if the credentials were not valid.

- `get_service`: 
   - Creates a service that can interact with the tbp calendars.
   - _Inputs_: `http` The authorized Http object
   - _Outputs_: The calendar service or `None` if the http object doesn't exist.

## Event Format
The format of google calendar events is as follows, though you shouldn't need to directly interact with it outside of the existing `CalendarEvent` and `EventShift` methods.
```
event = {   
   'summary': EVENT_NAME,  
   'location': LOCATION,   
    'start': {   
        'dateTime': '2013-10-08T10:00:00.000-07:00',   
        'timeZone': 'America/Detroit'   
    },   
    'end': {   
        'dateTime': '2013-10-08T10:25:00.000-07:00',   
        'timeZone': 'America/Detroit'   
    },   
}
```  

