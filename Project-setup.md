# A potential setup

So you decided to give Qoopido.demand a try and wonder how to integrate it into your project? Read on to learn the very basics of how to achieve that - it's easy!

At first integrate the implementation code into your main HTML file like in the following snippet:

```javascript
!function(a,b,c){!function(d,e,f,g,h){g=e.getElementsByTagName(f)[0],h=e.createElement(f),d.demand={url:a,main:b,settings:c},h.async=1,h.src=a,g.parentNode.insertBefore(h,g)}(window,document,"script")}
("/src/demand.js","app/main",{base:"/demo",version:"1.0.0"});
```

You will have to adjust the three paths/URLs from the second line of the above snippet accordingly. I personally recommend to load Qoopido.demand via jsdelivr which would mean that ```/src/demand.js```will have to be changed to something like ```//cdn.jsdelivr.net/qoopido.demand/1.1.1/demand.js```.

```app/main``` should be changed to the path/URL of your main module which Qoopido.demand will automatically load after itself is successfully initialized. Note that when loading modules you can usually omit the file extension, in this case ```.js```.

the ```base``` path is the root path of your modules and will default to ```/```which corresponds to your webserver's document root.

As a result, after Qoopido.demand is initialized it will load the main module from ```/demo/app/main.js```. If you wonder why I did not set base to be ```/demo/app``` there is a simlpe explanation:

If I leave base to be ```/demo``` and set the main module's path to ```/app/main``` this will lead to my modules having something like a global module namespace of ```/app``` which I personally find useful and desirable. So all my modules will reside in an ```/app``` folder and will be registered under an ```/app```namespace within Qoopido.demand.

> I personally like the idea of central versioning for various (mostly performance and cache related) reasons. By including a ```version```in this example I hope to encourage others to also utilize this behaviour.

## writing the main module
In the previous section you learnt how to basically setup your project. This section will deal with the next step which is writing your first module from which you will afterwards continue to load modules and functionality.

**to be continued**