`ghcjs-boot` builds some modified packages, but when a user installs such a package manually, they can get a wrong version without ghcjs support from hackage. while there doesn't seem to be a perfect solution yet, we can mostly remedy this by offering updated packages on `hackage.ghcjs.org`

some considerations

  - we can use the `.yaml` files in shims do describe additional dependencies (dependencies are always for the library section of the packages)
  - we can monitor shims and hackage, and automatically generate an updated package on `hackage.ghcjs.org`
  - newer packages are preferred by cabal, not doing anything might be worse than having a possibly wrong updated package
  - we should also have support for patches, so we can handle the `ghcjs-boot` packages
  - send warnings/errors to admin (or status page) when patches don't apply or some foreign code file in a package has changed.

some cabal issues need to be sorted (ghcjs branch of cabal library):

  - rebase on latest master, check for issues, clean up as much as possible
  - ghcjs has an `impl` flag for both `ghcjs` and `ghc`, so that for example the `impl(ghc >= 7.8)` and `impl(ghcjs >= 0.1.0)` flags are active at the same time, but this seems to be buggy now, fix this
  - ghcjs support also adds a `ghcjs-options` field. change the handling so that if there's no `ghcjs-options` field is there, `ghc-options` is used. if both are there, the correct behaviour might be combining them, with `ghcjs-options` overriding `ghc-options` (see the `CompilerId` derived compiler (`Maybe` field for parent) in `Distribution.Compiler` to implement this in the general case
  - make sure that `.js` files are installed correctly (how do we handle `#ifdef`, currently only at compile time, where ghcjs pulls files through cpp, but link time conditionals would be useful)
  - update `cabal test` for ghcjs, to run the testsuite with `node.js` (and there should probably be some way to configure the name/location)
  - come up with some way to do these common things with `js-sources`:
    - sources that are typically loaded from a cdn
    - original source and source map for files that were generated from another language, like typescript or coffeescript
    - closure compiler externs descriptions