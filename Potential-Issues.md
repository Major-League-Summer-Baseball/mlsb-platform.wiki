# Potential Issues

***
## Pages failed to load
* **Standings page:** - this could be that key error due to a team playing a game in a league they do not belong to (Hopefully soon to be fixed)

## Importing teams
* Extra commas - the parsing when importing players is very basic and will choke if one of the columns contains a comma. Easy to spot in a text editor since 
* Decoding issue - sometimes a file cannot be decoded using UTF-8 and will not give an error (only in browser console log).
* Any server error will not display why it failed and you will need to look at the browser`s console log and heroku logs to debug