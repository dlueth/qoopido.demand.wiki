## Introduction

As stated earlier I used to be a big fan of require.js. The reason for this was that require.js allowed me to do one thing I was absolutely keen about:

**Load things only when I need them, never before.**

Although this is absolutely possible with require.js it is not something that is encouraged. In fact, it is discouraged explicitly.

But there still is a very very valid reason for exactly this:

The user visiting your site expects it to be fast, ideally it should be fully loaded within a single second, even on 3G, which is absolutely impossible in 99.9% of the cases.

Nowadays almost every developer shoudl be aware of performance being quite important to further improve sales/conversion/whatever. What people usually do is that they rely on tools solely to account for that problem. This does indeed work to some degree but the solution will be far from ideal.

Perceived loading time and performance are, in the end, far more than setting up and running a stack of tools that try to minify and/or concat/bundle your myriad of scripts. It is more like science, psychology!

By accepting this fact you will sooner or later be able to further optimize any site you develop - far more than any tool you can think of is able to.

Have you ever wondered why these tiny Bose systems sound just like huge speakers? The reason is not that Bose has broken the laws of physics which others are incapable of:

They invest in psychoacoustics and research each and every possible way to trick the human ear and brain into "hearing" things that are not really present!

## So what can we do?

We are able to build our sites in a way that gives the user the impression of facing a completely loaded site where it is, in fact, not even close. The bare minimum HTML and styles need to be there, sure - but most other, more dynamic features can be deferred easily or even get completely layzyloaded when they are ultimately needed, e.g. on interaction with a button.

This has always been technically possible but I have yet to see a single site built this way. The reason for this moste likely is the complexity it involves.

Qoopido.demand solves this by making it dead simple to load almost everything asynchronous without any hazzle for the developer. Instead it uses an absolutely clean and promise-like interface that makes it a pleasure to work with!

Forget about having to bundle your scripts in a rather complex build-process and instead focus on writing high quality and exetndable modules.

Qoopido.demand encourages you to use HTTP/2 for highest performance gains but will still try to reduce the number of requests using a built-in genie auto-bundler.