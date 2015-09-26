# Hackage release checklist for 0.2.0 release

## GHCJS/ghcjs-base/shims

* make sure that that all RTS exceptions and synchronous threads work (nontermination, blockedindefinitely, wouldblock)
* merge uncontroversial `ghcjs-base` changes (ocharles)
* make `ghcjs-boot` look for `nodejs` and `node` programs by default
* look into reactive-banana weak references problem reported by apfelmus
* verify that closure compiler minification and uglifyjs works once again
* fix jsshell exit hang

## Examples

Make sure that all examples in `ghcjs-examples` compile and that documentation is ok

## Libraries

* merge `ghcjs-jquery` changes
* merge `ghcjs-vdom` changes (some bugfixes still needed)

## Documentation

* Write up release notes
* Add installation instructions with stack
* Clean up wiki, clearly mark all outdated content if it needs to be preserved