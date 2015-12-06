# Functions

Brief description of functions in UI.js of importance to UI extension develoeprs


## newCalCall()

passed as a callback, creates a new calendar from backend.js

## removeEvent(year, month, dayOfMonth, UUID)

self explanatory

UUID - unique ID per every event

## addNewEvent(name, description, timeStart, timeEnd, date)

self explanatory

date - must be parsable by Date.parse()
[Date.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)

timeend - must be format HH:MM PM/AM

timestart - must be format HH:MM PM/AM

date (like 12/6/2015) - must be parsable by Date.parse()
[Date.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)
