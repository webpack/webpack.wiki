# Big changes

* webpack now these supports module types:
  * javascript/auto: (The default one in webpack 3) Javascript module with all module systems enabled: CommonJS, AMD, ESM
  * javascript/esm: EcmaScript modules, all other module system are not available
  * json: JSON data
  * webassembly/experimental: WebAssembly modules (currently experimental)

# Features

* Instead of a JSONP function a JSONP array is used -> async support
* Plugins added via CLI are prepended to take priority over config plugins
* `sideEffects: false` is now supported in package.json
* Module type is automatically choosen for mjs, json and wasm extensions. Other extensions need to be configured via module.rules[].type
* Templates for chunks may no generate multiple assets
* added `loaderContext.rootContext` which points to the `context` options. Loaders may use it to make stuff relative to the application root.

# Bugfixes

* Generated comments no longer break on `*/`
* webpack no longer modifies the passed options object

# Changes

* script tags are no longer `text/javascript` and `async` as this are the default values (saves a few bytes)

# Removed features

* removed `module.loaders`
* removed `loaderContext.options`
* removed `Compilation.notCacheable` flag

# Performance

* Parser uses StackedSetMap (LevelDB-like datastructure) instead of Arrays
* `Chunk.chunks/parents/blocks` is no longer a array property. A Set is used internally and there are methods to access it.

# Breaking changes for plugins

* Chunk.chunks is no longer an Array. Use methods to modify.
* `Parser.scope.renames` and `Parser.scope.definitions` are no longer Objects/Arrays, but Map/Sets.
* `Compiler.options` is no longer set while applying plugins



# TODO

https://github.com/webpack/webpack/pull/5066
https://github.com/webpack/webpack/pull/5155
https://github.com/webpack/webpack/pull/5221
https://github.com/webpack/webpack/pull/5229
https://github.com/webpack/webpack/pull/5322
https://github.com/webpack/webpack/pull/5359
https://github.com/webpack/webpack/pull/5435
https://github.com/webpack/webpack/pull/5459
https://github.com/webpack/webpack/pull/5559
https://github.com/webpack/webpack/pull/5651
https://github.com/webpack/webpack/pull/5709
https://github.com/webpack/webpack/pull/5739
https://github.com/webpack/webpack/pull/5809
https://github.com/webpack/webpack/pull/5815
https://github.com/webpack/webpack/pull/5925
https://github.com/webpack/webpack/pull/5945
https://github.com/webpack/webpack/pull/5779