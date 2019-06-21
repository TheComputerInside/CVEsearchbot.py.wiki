This page is for reviewing news and fixes for the bot, since as of today (2019/06/21) there has been an issue with a certain API and I'd rather you were informed about it than just silently pushing a fix (read: band-aid) and hoping it works.

Today I discovered that the script was crashing every time a specific CVE was looked up (it returned a really weird "buffering" error from the webserver... which I have never seen before). It was quickly found out that the webserver that houses the webapp for the API appears to be having some kind of issue. It says it has some kind of DNS issue, but I've been told by people more well-versed in ops that it could have something to do with loss of app contact. 

All of this doesn't really matter, since it's affecting the whole script, and I'd rather it didn't crash every time a CVE was searched with cve.circl.lu (therefore and by extension, PyCVESearch). 

A fix is being worked on. I've added error handling and it does push the error message to the channel (even though it still does take some time... so be patient!). It should still work after the API comes back up, but I will be testing it regardless to avoid this kind of thing again. 


Thank you for your patience whilst I get this and the actual bot code updated. I don't really have any idea as to when the API will be back, but hopefully it will be soon enough.