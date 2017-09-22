# Features

* Instead of a JSONP function a JSONP array is used -> async support
* Plugins added via CLI are prepended to take priority over config plugins
* `sideEffects: false` is now supported in package.json

# Bugfixes

* Generated comments no longer break on `*/`

# Changes

* script tags are no longer `text/javascript` and `async` as this are the default values (saves a few bytes)

# Performance

* Parser uses StackedSetMap (LevelDB-like datastructure) instead of Arrays
* `Chunk.chunks/parents/blocks` is no longer a array property. A Set is used internally and there are methods to access it.



# TODO

https://github.com/webpack/webpack/pull/5066
https://github.com/webpack/webpack/pull/5155