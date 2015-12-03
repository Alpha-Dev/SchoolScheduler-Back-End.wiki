Welcome to the SchoolScheduler-Back-End wiki!

## Structure
backend.js - interfaces with the Google Drive REST API (planned interfacing with the Google URL shortner API as well)

UI.js - script for the UI to utilize backend.js with any webpage

debug.js - functions designed to only debug and test your scripts, not really for designed for actual use

## How it works
Our schoolscheduler backend is more or less just another frontend that normal users who aren't managing calendars see. This is thanks to Google Drive and the fact that it gives any user 15 GB free on sign up, allowing us to hold hundreds of thousands of accounts. Because we use Google Accounts OAuth it retracts the need for our own login and authorization servers, speeding up the development cycle, as well as preventing us from having to host our own.

_What does it do?_

Linkus/SchoolScheduler 

- Uses your Google Account to log in

- Uses your Google Drive to save a modify its own files to keep track

- Sets the previously stated files public so anyone can see the calendar

- Provides a nifty UI for people managing the calendars to edit their calendars quickly and simply.

It doesn't do much, but the concept speaks for itself.