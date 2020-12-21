# Resolving Error Messages:
Today (Dec 21, 2020) I received an error message that Javascript had a fatal error and frankly, the message was unclear which program(s) were generating or experiencing the error.  So I did what everyone does (or should do) when such an unknown-to-them error message occurs:  I googled it. The error message, according to Google, was attached to Discord file corruption.  

## Steps to replicate issue: 
* Restarted computer after some (other, not related to Discord) updates.
* Received Fatal Javascript error message. 
* Researched potential solution. 
* Clicked "Start" menu WIndows10 
* Typed "%localappdata%"
* Attempted to Delete all "Discord" files at this location.  
* Received error message the files could not be deleted because they were in use.
* Pressed Alt+Ctrl+Delete Keys to open task manager. 
* Expanded task manager to full screen. 
* Searched for an located the running Discord items and selected them (one by one) picking "End Process" next to each one. 
* Awaited the Discord Process to end. 
* Returned to Open windows Run and delete "%localappdata%" screen. Tried to delete again.  
* This time it was successful.
* Then I repeated opening RUN and typed this time "%appdata%
* Deleted the discord files. 
* Restarted the computer.
* Relogged into Discord.  

## SUCCESS! 