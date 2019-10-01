
### v0.1
* Initial commit


### v0.2
* Messages sent for !feed are now one singular message

### v0.3
* Messages sent for !feed are now using discord.py’s embed function

* All messages will be sent as embeds rather than regular text


### v0.4
* Added CVE search support

* Fixed a bug where sending an embed would happen regardless of whether or not the message contained any real content.

### v0.5
* Added metasploit search support

### v0.6
* Added shodan search support

### v0.7
* Shodan search function can now send screenshots! Sends screenshots in a separate message, if any.

### v0.8
* Changed bot prefix to ~ due to interference in multi-bot environments

* Added better error handling in the shodan-search routine due to complications with incorrect filters

* Added ~help and ~docs
* Added color codes to ~metasploit and ~shodan-search



### v0.9
* Added ~shodansafari

* Added a prototype ~exploitdb command (not usable in current state)

* Added better error-handling for the ~metasploit command, since some metasploit entries contain more than 2000 characters. Instead, a link will be posted to the CVE entry until I can properly implement character splitting. This error handling will be implemented throughout the entire script.

### v0.10 
* Added ~exploitdb command

* Even more error handling

* Added more colours/colors!

### v0.11
* Added better Shodan token tracking

* Optimized ~feed to produce more results per command. In the near-future, ~feed will be replaced with a better system. 

* ~feed now has a large amount of error handling to accommodate the optimization changes

* Added some tooltips for every command for the future optimization of the ~help command. 

* Added ~shdtokens to compliment the shodan token tracking changes


### v0.12
* ~help optimization overhaul
* ~version command added

### v0.13

* ~msbulletin command added
* ~help command fixed
* ~feed has been condensed to two commands and can now serve more than 3 CVE entries, depending on discord character limits.

### v0.13.1 (stable)

* added tooltips.txt to clean up code
* change (TM) in ~docs to proper unicode
* suddenly, everything is a dictionary
* started variable cleanup
* added more self-aware comments since they're true (long night)


## v0.20 (pre-release, current)

* ~feed and ~emergfixes have been totally removed
* ~shodan-search is now ~shodan
* Fixed ~help returning 'none' when no command was specified
* Since feedreader is no longer required, it has been removed
from the dependency list. 
* Unused Library Cleanup
* Comment Cleanup
* tooltips.txt modified for ~help changes and command removals.

As v0.20 is currently in pre-release, v0.13.1 can still be
considered a [current] release until v0.20 is [stable]. 

Other than feedreader being removed, no dependencies have been
changed.  