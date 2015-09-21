## Features planned

1. **add a handler for loading JSON**

   	Should be really useful when per module caching is implemented


## Features implemented
- ~~add per-module configuration for ```cache``` in general + ```version```and ```lifetime```~~

   	=> support was added in 1.1.2

- ~~add further stats to demand.list() method to list modules retrieved from cache and modules that got loaded~~

   	=> support for demand.list('hit') and demand.list('miss') was added in 1.1.2

- ~~add events like "load" and (cache) "hit" & "miss"~~

   	=> support was added slightly different in 1.1.2

- ~~add ability to load bundles~~

   	=> support was added in 1.1.1