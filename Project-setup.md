## 1. Setting things up

So you decided to give Qoopido.demand a try and wonder how to integrate it into your project? Read on to learn the very basics of how to achieve that - it's easy!

At first integrate the implementation code into your main HTML file like in the following snippet:

```javascript
!function(a,b,c){!function(d,e,f,g,h){g=e.getElementsByTagName(f)[0],h=e.createElement(f),d.demand={url:a,main:b,settings:c},h.async=1,h.src=a,g.parentNode.insertBefore(h,g)}(window,document,"script")}
("//cdn.jsdelivr.net/qoopido.demand/2.0.1/demand.js","app/main",{base:"/demo",version:"1.0.0"});
```

You will have to adjust the three paths/URLs from the second line of the above snippet accordingly. I personally recommend to load Qoopido.demand via jsdelivr which would mean that ```/src/demand.js```will have to be changed to something like ```//cdn.jsdelivr.net/qoopido.demand/2.0.1/demand.js```.

```app/main``` should be changed to the path/URL of your main module which Qoopido.demand will automatically load after itself is successfully initialized. Note that when loading modules you can usually omit the file extension, in this case ```.js```.

the ```base``` path is the root path of your modules and will default to ```/```which corresponds to your webserver's document root.

If you do need to support IE8 you will have to include an additional script in the head of your document or anywhere else pointing towards the file ```legacy.js``` which is also included in the Qoopido.demand distribution:

```javascript
<!--[if lte IE 8]>
	<script src="//cdn.jsdelivr.net/qoopido.demand/2.0.1/legacy.js"></script>
<![endif]-->
````

As a result, after Qoopido.demand is initialized it will load the main module from ```/demo/app/main.js```. If you wonder why I did not set base to be ```/demo/app``` there is a simlpe explanation:

If I leave base to be ```/demo``` and set the main module's path to ```/app/main``` this will lead to my modules having something like a global module namespace of ```/app``` which I personally find useful and desirable. So all my modules will reside in an ```/app``` folder and will be registered under an ```/app```namespace within Qoopido.demand.

> I personally like the idea of central versioning for various (mostly performance and cache related) reasons. By including a ```version```in this example I hope to encourage others to also utilize this behaviour.

## 2. writing the main module
In the previous section you learnt how to basically setup your project. This section will deal with the next step which is writing your first module from which you will afterwards continue to provide & load modules and functionality.

To continue please create your main module's file ```/demo/app/main.js```, open it in your favorite editor and copy & paste the following snippet:

```javascript
;(function(global) {
	'use strict';

	function definition(demand, provide) {
		function Main() {
		}

		Main.prototype = {
		};

		return new Main();
	}
	
	provide([ 'demand', 'provide' ], definition);
}(this));
```

You will notice that I put all my modules in an IIFE to make sure they have their own scope which is a good idea in general. This will also ensure they do not leak any variables into global scope. I do usually tend to pass in global variables I need within the IIFE as arguments to benefit when minifying my modules. Next is the ```'use strict';``` statement which I would also greatly encourage you to use.

To continue I would like to ask you to look at the last two lines within the IIFE. ```provide``` is the counterpart of Qoopido.demand's ```demand``` method which is used to declare modules and request their dependencies. If you are used to require.js ```provide``` is the equivalent of require.js's ```define``` method with a slightly different syntax.

What you see here is that we want to provide an anonymous ```definition``` (the provide call lacks a first string argument that would set its ```path```) that depends on the modules ```demand```and ```provide```. Those two dependencies are reserved keywords within Qoopido.demand for they are not real modules but will resolve to a localized version of the global ```demand``` and ```provide``` methods. ```localized``` in a way that they will have their internal ```root```set to the requesting modules one. What this means is that when I do call them with relative paths from within the definitions scope they will in case of our main module be resolved relative to ```'/app'```.

**to be continued**