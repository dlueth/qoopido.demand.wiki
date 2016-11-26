## Release 3.5.7
### Verdict

While updating and testing my latest projects to the new revision I stumbled across some IE related bugs which should now be fixed!

### Changes in detail
- fix bug in defer (setImmediate polyfill)
- fix bug in XHR module

### Changes in detail

## Release 3.5.6
### Verdict

I wanted to switch from NPM to yarn and had done some minor refactorings already ;)

### Changes in detail
- Replace NPM with yarn
- removed some unneeded if-conditions
- refactored XHR/XDR related code into a publicly available (but very basic) module

## Release 3.5.5
### Verdict

I have been thinking about integrating Qoopido.demand into a code quality service for quite a long time now and finally decided to give code climate a try. In response to this I did some major refactoring improving general code quality

### Changes in detail
- reintroduced .eslintrc
- refactored some code to reduce duplication

## Release 3.5.4
### Verdict

Just a minor release adding the genie auto-bundler's hashing algo as publicly available module


## Release 3.5.3
### Verdict

This is mainly a refactoring release. Many things got cleaned up, restructured, rewritten and/or more encapsulated. Especially the changes to Pledges open new possibilities to better structure your module loading which can greatly(!) improve perceived loading time and performance for the end user. These changes are also able to compensate some of the drawbacks of HTTP/2 (concurrently loading any(!) number of resources).

### Changes in detail

- refactored code to match stricter ESLint rules
- implemented "defer" function (setImmediate Polyfill) to get rid of setTimeout where applicable
- implemented "iterate" function to replace most for-loops (available as "/demand/function/iterate")
- refactored Pledge module
	- added "always" method to make structured/hierarchical loading much easier
	- added "catch" method
	- changed from immediate invocation to utilizing "defer"
	- added methods "isPending", "isResolved" and "isRejected"
- refactored Queue module
	- removed code required for demand only, should now be universally usable
	- encapsulated implementation specific code in a "QueueHandler"
	- made publicly available as "/demand/queue"
- renamed DemandError module to Failure (available as "/demand/Failure")
- implemented Uuid module (available as "/demand/uuid")