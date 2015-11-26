# Functions

Brief description of functions in backend.js of importance to UI developers. I also need to fix the spelling of calendar.


## init(NewCalCall, OnCalRecieve, authCall)

Initializes and connects backend.js and the UI together. CALL THIS FIRST!

**NewCalCall** - called when a new calendar is needed (aka user does not have a pre-existing calendar). Tells UI to display a popup/message and waits for the UI to call a function in backend.js. Function in the form of **NewCalCall()**

**OnCalRecieve** - called when a calendar is retrieved (old or new) indicates that backend.js has finished running and is waiting for the UI to begin manipulating the calendar. Passes the FileID for the calendar. FileID will be needed for other functions. Function in the form of **OnCalRecieve(fileId)**

**authCall** - called when an account's authorization has compeleted, and passe sin one argument, the error. If there is no error the value will be null, otherwise there will be a specific value corresponding to the error. Function in the form of **authCall(error)**

## updateCalendar(value, FileID)

Updates the calendar by rewriting the entire file (should use patching)

**value** - new calendar json value. Must be the complete file with new additions appended onto the original

**FileID** - file ID for the calendar


## checkAuth()

Asks the user for authorization to manipulate their Google Drive and files. No params, should be called on a button press by UI.

## insertCalendar(template)

Creates a brand new calendar with a specified value/template in the json. Calls OnCalRecieve (which should have been defined first in init()) when the calendar is created, passing the UI the fileID.