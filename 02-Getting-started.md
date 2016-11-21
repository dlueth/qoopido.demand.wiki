# Qoopido.demand basics

## Loading Qoopido.demand
Use the following code snippet in a standalone script tag before the closing body tag to asynchronously load Qoopido.demand:

```javascript
!function(a,b,c){!function(d,e,f,g,h){g=e.getElementsByTagName(f)[0],h=e.createElement(f),d.demand={url:a,main:b,settings:c},h.async=1,h.src=a,g.parentNode.insertBefore(h,g)}(window,document,"script")}
("//cdn.jsdelivr.net/qoopido.demand/3.5.3/demand.js", "app/main", { base: "/demo", version: "1.0.0" });
```

The code snippet is very similar to the one Google Analytics utilizes. The outer function allows you to specify a URL from which to load Qoopido.demand itself as well as a path to the main module and an object of configuration options. If the path to the main module is relative it will be resolved relative to the ```base``` configuration option.

## Your very first module
If you include the above code snippet Qoopido.demand will automatically load the ```app/main``` module from the file ```/demo/app/main.js```. As ```app/main``` is a module it will get cached by Qoopido.demand and it also has to follow Qoopio.demand's module syntax which is really simple and might remind you of require.js AMD modules.

The ```app/main``` module will, at the beginning, look very similar to the following example:

```javascript
(function(global) {
	'use strict';

	function definition(demand, provide) {
		demand
			.configure({
				pattern: {
				},
				modules: {
				}
			});
			
		return true;
	}
	
	provide([ 'demand', 'provide' ], definition);
}(this));
```
Instead of returning ```true``` you might as well return anything that represents your ```app/main``` module. But keep in mind to at least return anything at all.

Within the ```definition``` function the call to ```demand.configure``` is used to configure Qoopido.demand for your project. If you are only writing and loading Qoopido.demand modules you may even omit this call when all of your modules are residing in the ```/demo/app``` directory.

The ```provide``` call at the end is very similar to require.js ```define```. By requesting ```demand``` and ```provide``` as dependencies your main module will receive localized versions of both as arguments. ```localized``` means that any module requested with a relative path will get resolved relative to the requesting parent module, in this case ```app```.

## Very basic configuration
In case you want to load modules from other sources than your ```/demo/app``` directory or you want to load legacy JavaScript you will need some additional configuration.

### Loading from different sources
Qoopido.demand uses ```pattern``` to determine from which URL a module will finally get loaded. Any given path for a requested module will be matched against all known ```pattern``` to find the best match. Longer ```pattern``` take over precedence and generally weigh higher than shorter ```pattern```.

If you would like to, e.g., load modules of Qoopido.nucleus library from jsdelivr you would have to define the following pattern:

```javascript
demand
	.configure({
		pattern: {
			'/nucleus/': '//cdn.jsdelivr.net/qoopido.nucleus/2.0.1/'
		}
	});
```

This ```pattern``` will configure Qoopido.demand to load any module starting with ```/nucleus/``` to get loaded from jsdelivr. It will simply append the rest of the module's path to the URL. So if you request ```/nucleus/dom/element``` Qoopido.demand will actually load and cache ```//cdn.jsdelivr.net/qoopido.nucleus/2.0.1/dom/element.js```.

### Configuring modules
Anything loaded via Qoopido.demand is a ```module```. For loading legacy JavaScript like jQuery you will use Qoopido.demand's ```legacy``` handler. A handler is a module itself but unlike normal modules Qoopido.demand will try to autoload any handler without an explicit ```pattern``` declaration from its own location.

Due to the very nature of legacy JavaScript not automatically resolving via Qoopido.demand the ```legacy``` handler needs a per module ```probe``` configuration quite similar to require.js shims. Look at the following example of how simple a configuration for something like jQuery is:

```javascript
demand
	.configure({
		pattern: {
			'/jquery': '//cdn.jsdelivr.net/jquery/1.11.3/jquery.min'
		},
		modules: {
			'/demand/handler/legacy': {
				'/jquery': {
					probe: function() { return global.jQuery; }
				}
			}
		}
	});
```

If this configuration is present you may simply load jQuery by demanding ```legacy!/jquery``` in any of your modules depending on it - easy ;)

And if you know that everything is a module you also know that you may even you demand to configure your very own JavaScript modules!