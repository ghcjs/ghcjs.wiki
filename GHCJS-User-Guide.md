Introduction
============

Using GHCJS is mostly the same as working with GHC: Most of the command-line options are the same, you install packages with Cabal. This page is for end users, a page with developer information will be added later.

To be described here:

* GHCJS features and limitations
* Installing and booting GHCJS
  * requirements
  * known issues
  * file locations
* Running and deploying GHCJS programs
  * testing in terminal
  * minification and compression
  * custom deployment
  * advanced linking: multiple bundles for incremental loading
* Interacting with JavaScript
  * Running Haskell threads
  * The `JSRef` type
  * Event handling and callbacks
  * Unboxed arrays and `ArrayBuffer`
  * The `javascript` foreign import calling convention
  * Using `ccall` imports
* The GHCJS runtime
  * Runtime settings
  * Haskell data: The stack and heap
  * The main loop and scheduler: Synchronous and asynchronous threads
  * Memory management: CAFs and weak references
* Working with packages and non-Haskell dependencies (shims)
* Command line reference (differences from GHC only)
* Debugging, tracing and profiling
  * debug information
  * options for debug tracing
  * using JavaScript debugging tools