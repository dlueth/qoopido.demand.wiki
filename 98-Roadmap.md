## Features planned

work on 4.0.0 is progressing quite well and will most likely contain:
- complete rewrite
- break down codebase into much smaller and more manageable chunks via **gulp-include**
- increase efficiency by greatly reducing internal overhead
- reduce memory consumption due to reduced Pledge (aka Promise) usage
- less performance impact due to internally deferring certain executions (aka setAsap)
- >30% faster for both cached and uncached resources
- support for fallback-URLs

## Features implemented
- ~~investigate pros/cons to be able to hook into dependency resolution~~

   	~~This would, e.g., enable something like "auto-bundling" (combining several dependencies into a single request) without having to change anything in your code~~

   	=> implemented in 3.5.0

- ~~create plugin for lz-string compression of localStorage cache~~

   	=> implemented in 2.0.3

- ~~implement events and enable registration of listeners~~

   	=> implemented in 2.0.3 for cacheHit, cacheMiss, cacheStore, cacheExceed

- ~~implement dependency definition and resolution for non-modules~~~

   	=> implemented in 2.0.0

- ~~implement content-type checking for handler~~

   	=> implemented in 1.1.3

- ~~add handler for loading JSON~~

   	=> handler was added in 1.1.3

- ~~add per-module configuration for ```cache``` in general + ```version```and ```lifetime```~~

   	=> support was added in 1.1.2

- ~~add further stats to demand.list() method to list modules retrieved from cache and modules that got loaded~~

   	=> support for demand.list('hit') and demand.list('miss') was added in 1.1.2

- ~~add events like "load" and (cache) "hit" & "miss"~~

   	=> support was added slightly different in 1.1.2

- ~~add ability to load bundles~~

   	=> support was added in 1.1.1