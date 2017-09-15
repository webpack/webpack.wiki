# Features

* Instead of a JSONP function a JSONP array is used -> async support
* Plugins added via CLI are prepended to take priority over config plugins
* Parser uses StackedSetMap (LevelDB-like datastructure) instead of Arrays

# Bugfixes

* Generated comments no longer break on `*/`

