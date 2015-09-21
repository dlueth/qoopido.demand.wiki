## Features planned

1. **add per-module configuration for ```cache``` in general + ```version```and ```lifetime```**

	Might be helpful under certain, yet realistic conditions


2. **add further stats to demand.list() method to list modules retrieved from cache and modules that got loaded**

   	Adds the possibility to check effectiveness


3. **add a handler for loading JSON**

   	Should be really useful when per module caching is implemented


## Features implemented
- ~~add ability to load bundles~~: support was added in 1.1.1
- ~~add events like "load" and (cache) "hit" & "miss"~~: will most likely be incorporated into demand.list method