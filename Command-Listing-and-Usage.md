# Command Listing and Usage tooltips


## ~feed
Usage: ~feed, ~feed2

_Gets some of the newest vulnerabilities. 3-4 vulns in each command thanks to character limits in discord._

Output example:
<I need to upload some images. soz :(>


## ~cvesearch
Usage: ~cvesearch CVE-YYYY-#####

_Searches for a specific vulnerability by CVE identifier. You **MUST** use standard CVE convention when using this command._

## ~metasploit
Usage: ~metasploit CVE-YYYY-#

_Searches for a metasploit module for a specific vulnerability, if any._

## ~shodan-search
Usage: ~shodan-search filter:”param”...
_Searches for the top result based on filters given. If the entry in question has a screenshot, it will be sent as well._

Parameters returned: 

ip-str(string), timestamp(string), product(string), data(string), screenshot(string, bytestring, image[png])

## ~shodansafari

Usage: ~shodansafari port:”[80,5900,etc]" filter:"param"...

_Screenshots-only mode ~shodan-search._

Returns: image[large jpg/JFIF]

## ~shdtokens

_Gets how many query credits you have left. Tokens refresh every month._

_Note: This command takes a minute to run. I think I might have to implement a 
little idle message that gets deleted shortly before the token message gets 
posted_

## ~docs

_Gets the official(TM) documentation_

## ~help

Usage: ~help [command(optional)]

_Gets the help dialog. Also gets the tooltip for a specified command, if any._

## ~exploitdb

Usage: ~exploitdb CVE-YYYY-######

_Gets the exploit-db entry for a CVE ID, if any._

Parameters returned: title(str), source(str), file(str)


## ~msbulletin

Usage: ~msbulletin CVE-YYYY-######

_Gets the Microsoft Security Bulletin for a specific vulnerability, if any_

## ~emergfixes

_redirects to the [fixes and news page](https://github.com/TheComputerInside/CVEsearchbot.py/wiki/Fixes-and-news%3F)_. This was added as a result of some issues with a particular API that caused the script to crash and restart (somehow). 
