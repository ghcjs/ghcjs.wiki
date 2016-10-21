## Introduction

Using GHCJS is mostly the same as working with GHC: Most of the command-line options are the same, you install packages with Cabal. This page is for end users, a page with developer information will be added later.

## Basic Project Setup with Stack

A basic understanding of stack is assumed in this section. Before diving into the explanation, I'd like to mention that Chris Allen offers a [ghcjs starter project](https://github.com/bitemyapp/ghcjs-starter-project). You can learn details of setting up a GHCJS project with his starter kit.

First, learn to set up your `stack.yaml` for GHCJS from https://docs.haskellstack.org/en/stable/ghcjs/. After setting up `stack.yaml` for GHCJS, execute

```
stack setup
```

to install GHCJS. You can build your project with

```
stack build
```

To launch GHCJS REPL, execute

```
stack ghci
```

or

```
stack repl
```

With some versions of stack or GHCJS, `stack ghci` or `stack repl` may not work. In that case, try

```
stack exec -- ghcjs --interactive
```

Strangely, some versions of GHCJS don't support REPL. Thus, if GHCJS reports that it doesn't support interactive REPL, change the version of GHCJS in `stack.yaml` and try again.

### Stack Installation Path

It seems ghcjs programs built by stack are stored in `stack path --dist-dir` and `stack path --local-install-dir`. If you want to know more stack paths, execute `stack path` on a shell.

## Interacting with JavaScript

* [Foreign Function Interface (FFI)](https://github.com/ghcjs/ghcjs/blob/master/doc/foreign-function-interface.md)
* [Marhsalling between Javascript and Haskell](https://github.com/ghcjs/ghcjs-base/)

## To be described here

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