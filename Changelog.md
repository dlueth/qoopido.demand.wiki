# Changelog
## 3.5.3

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