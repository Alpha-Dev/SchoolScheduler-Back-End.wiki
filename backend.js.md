# Functions

Brief description of functions in backend.js of importance to UI developers


## init(NewCalCall, OnCalRecieve)

**NewCalCall** - called when a new calendar is needed (aka user does not have a pre-existing calendar). Tells UI to display a popup/message

**OnCalRecieve** - called when a calendar is retrieved (old or new) indicates that backend.js has finished running and is waiting for the UI to begin manipulating the calendar 