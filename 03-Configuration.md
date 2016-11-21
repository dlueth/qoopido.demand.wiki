## Options in detail

You already learnt that the Qoopido.demand's code snippet's third parameter is a configuration object that will in most cases already set configuration options for ```base``` as well as ```version```. In cases where ```cache``` is enabled (which it is by default) this is the minimum required as a sane default for Qoopido.demand.

Within your ```main``` module you will most likely configure Qoopido.demand's ```pattern``` as well as ```modules``` which hast been dealt with in [02 Getting started](https://github.com/dlueth/qoopido.demand/wiki/02-Getting-started).

For the sake of completeness or if you really want to utilize a very fine grained cache-control see the following code snippet which explains every possible option, its default value and variants:

```javascript
demand
	.configure({
		// enables or disables caching in general (when true/false)
		// optional, defaults to "true"
		cache: true,
		
		// fine grained cache control (when object)
		// any path or part of a path can be set to true to 
		// activate caching or false to disable it.
		// The longest matching path wins over others.
		cache: {
			'/demand/':     true,
			'/app/':        true,
			'/app/nocache': false
		},
					
		// cache will be validated against version
		// optional, defaults to "undefined"
		version: '1.0.0',
					
		// cache will be validated against lifetime, if > 0
		// optional, defaults to "0" (unlimited)
		// unit: seconds
		lifetime: 60,
					
		// sets the timeout for XHR requests
		// optional, defaults to "8" (limited to "2" up to "12")
		// unit: seconds
		timeout: 8, 
					
		// base path from where your relative 
		// dependencies get loaded
		// optional, defaults to "/"
		base: '[path/url to your scripts]',
					
		pattern: {
		},
		
		modules: {
		}
	});
```