# introduction

Times are exciting if you love Haskell and the web. GHCJS provides a threaded Haskell runtime and supports almost all GHC features (\*). A default GHCJS installation comes with a whole bunch of well-known libraries (\*\*), more packages can be installed with `cabal-install`. We try to support packages with as few changes as possible, not only because it makes it possible to use more existing code on the web, but also because it gives us access to a vast amount of code to test our own tools. Did you know that we often test GHCJS by compiling the test suite of some existing package, running it with [node.js](http://nodejs.org/)?

Having a fully featured Haskell runtime system available in the browser has the additional advantage of bringing in the world's most ubiquitous GUI toolkit. We hope that this will not just allow Haskell to be used for web programming, but also that it will bring better tools to Haskell itself, and that it will inspire people to show and share what they can do with the language, and how they do it.

Last year, we had a great [Google Summer of Code](http://www.google-melange.com/) project by [Dan Frumin](https://github.com/co-dan), his [interactive diagrams pastebin](http://paste.hskll.org/) runs Haskell in a sandbox on the server, rendering [diagrams](http://projects.haskell.org/diagrams/) to SVG. When the entered code is not a diagram but a function that produces one, it shows an interactive user interface to the client, using GHCJS to compile the code for it. Dan helped the GHCJS project greatly in the early stages by providing feedback, documentation, code and a concrete use case, even though it often took a lot of time and effort to get the compiler and dependencies installed. Fortunately, things look much better in that respect this year.

With the release of GHC 7.8.1 imminent, we are getting ready for our first GHCJS release to the public, which means uploading a package to [hackage](http://hackage.haskell.org/). Gone are the days of running everything in [Vagrant](http://www.vagrantup.com/), setting up everything just right to make it work, until you touched anything, or sneezed. Believe it or not, the installation instructions in the [README](https://github.com/ghcjs/ghcjs/blob/master/README.markdown) actually work (or if they don't, please file a ticket), even Windows is supported. Hopefully this means more users, more feedback, more activity. Scary stuff!

Now that the installation issues have been sorted out, we will be focusing again on the compiler, improving performance, code size and fixing bugs.

# Project ideas

Below are a few project ideas to help you get started. You are of course welcome to come up with your own idea. Keep in mind that a good project should have a clear goal and sufficiently limited scope.

Don't worry if you don't have much experience writing compilers or JavaScript (the JS used in GHCJS is actually pretty simple!), there will always be people around to help you when you get stuck. If you have reasonably good Haskell skills, you should be able to complete the projects and learn something about GHC/GHCJS internals and Haskell compilation/evaluation to boot!

If you need help writing your proposal or want to discuss ideas first, you can join the `#ghcjs` and `#haskell-gsoc` IRC channels on [freenode](http://freenode.net/).

## Debugging and heap inspection

All GHCJS runtime data structures are regular JavaScript objects. For example a Haskell thunk is an object that contains a function to evaluate the thunk, and extra data required for evaluation, like captured variables. We can walk the data structures to find out everything that a Haskell thread in the GHCJS runtime has access to. The reason we do it this way (as opposed to using JavaScript closures, which are opaque) is to improve memory management: We can keep track of which CAFs (top-level thunks) are still being referenced, which weak references are dead, or which threads are stuck indefinitely on an MVar, and take appropriate action (like freeing a CAF, running a finaliser or throwing an exception). It also allows us to experiment with other cool things in the future: For example we could write something to serialise a thunk and evaluate it in a [web worker](http://www.w3.org/TR/workers/) process, or on a different machine.

To support threading, all Haskell code is run from a [main loop](https://github.com/ghcjs/shims/blob/032ef2d2cd65e18ab8552c423f642eb30cb558d6/src/thread.js#L505) that can pre-empt computations. The main loop also suspends itself from time to time to let the browser handle events and redraw the page. This means that we have a single point that controls the whole computation, where we can inspect everything the code is working on.

With these two features combined, and the GUI of the browser, we can easily build something that lets us step through the evaluation of Haskell code. A very simple example can be found here: [http://hdiff.luite.com/reduce/](http://hdiff.luite.com/reduce/) (warning: it's a one evening project and it's compiled with an ancient GHCJS, so it's very rough). The project would involve building on this idea, expanding it into a proper debugger with tracing and stepping, possibly even backwards stepping.

## Profiling support

While browsers come with good built-in performance analysis tools, Haskell's laziness makes the information much less usable than it is for plain JS programs. In addition, we lose all caller/callee information due to the main loop. When we scale up to bigger programs, it would be useful to have better information that makes use of GHC's cost center features. 

Since we're running in a browser we can easily throw in an interactive user interface once the groundwork is done. For example memory leaks in complex FRP systems can be notoriously hard to find. With a profiling/debugging GUI in place, we could pause a program, start profiling, fire some event, and get information on where exactly memory is allocated and retained for handling the event.

The project would require changing GHCJS to optionally emit cost center information in the generated code and have the main loop charge the correct center based on this. Both memory and CPU counters should work. A simpler variant for CPU profiling that would not require recompilation could rewrite profile output from JS engines to map non-exported names to something that refers to a recognisable place in the Haskell source.

## FRP integration

Since GHCJS supports most GHC features, like threads and synchronisation primitives, and weak references (which [Sodium](http://hackage.haskell.org/package/sodium) uses to clean up its FRP graph for example), we don't need to write a new FRP library for GHCJS. What can still be improved is how exactly we map reactive values (`Behaviour`) to things in the browser.

For JavaScript we have libraries like [react](http://facebook.github.io/react/), where the programmer works with a proxy for the DOM and the library makes sure that the browser only needs to redraw parts of the document that have actually changed. With Haskell we can do better (obviously!): Since all our data is immutable, it's easy to find out which parts have been replaced since the last update (using some low-level inspection in the RTS), regardless of what method we used to manipulate the data.

The goal then becomes finding the right way to map Haskell values to the DOM, so that updates can be done incrementally, with minimal redraws. This will likely require some JavaScript support to inspect values on the heap. The result should be a library that performs this mapping, possibly from an intermediate proxy DOM, or directly with functions converting arbitrary data. 

## Cabal integration for JavaScript libraries

Currently, support for JavaScript-specific things in Cabal is very limited. GHCJS has the [shims](https://github.com/ghcjs/shims) repository to fill the gap: Packages that require external JavaScript code list their dependencies in a yaml file, and the code or libraries are added to the repository. This is a temporary measure though: Eventually we want packages to be able to supply their own JS files and library dependencies. Obviously we don't want something like [jQuery](https://jquery.com/) to be loaded more than once if multiple packages use it. Also, it's often better to load popular libraries from a [CDN](http://en.wikipedia.org/wiki/Content_delivery_network) instead of a local copy. 

The result of successful project would support the most common deployment scenarios, so that users can easily build web applications and include all JS dependencies, but also allow them to load libraries from a custom location, while retaining [minifyability](http://en.wikipedia.org/wiki/Minification_(programming)).

Other considerations:

 * we want to be able to use [closure compiler](https://code.google.com/p/closure-compiler/) to minify our JavaScript with `ADVANCED_OPTIMIZATIONS` enabled. Closure compiler requires [externs](https://developers.google.com/closure/compiler/docs/api-tutorial3) for a library, if we want to load it as a separate file (for example from a CDN). The system should keep track of these files.
 * how do we handle the situation were packages depend on different versions of a JS library?
 * what if a JS library itself has other JS dependencies?

## Cross-platform GUI framework

[ghcjs-dom](https://github.com/ghcjs/ghcjs-dom) is a library that lets you write cross-platform applications that can run in the browser with all code compiled to JavaScript by GHCJS, or as a native application, compiled by GHC, with the GUI in a [webkit frame](http://webkitgtk.org/). We can add more backends later, for example for [iOS UIWebView](https://developer.apple.com/library/ios/documentation/uikit/reference/UIWebView_Class/Reference/Reference.html) or [Android WebView](http://developer.android.com/reference/android/webkit/WebView.html). This makes `ghcjs-dom` a bit of a misnomer, since for native code, there is no dependency on GHCJS at all! Suggestions for new names are welcome (warning, name suggestions don't count as a GSoC project, but you might increase your chances of having your proposal accepted if you come up with a good name).

Unfortunately the `ghcjs-dom` bindings, being generated from [webkit idl](https://trac.webkit.org/wiki/WebKitIDL) descriptions are rather low level, imperative style. The goal of the project is to write a Haskell library that is actually nice to use for building a GUI on top of it. Broadly speaking, there are two options:

 1. Using ghcjs-dom for everything, adding DOM elements directly to the document, all event handlers written in Haskell. Although [HTML 5](http://www.w3.org/TR/html5/) features make this approach more feasible than it used to be, it still involves a great deal of low level work. On the upside, it keeps all the power on the Haskell side, and it doesn't require any extra dependencies, which should help make the project more portable. 
 2. On the JavaScript side, we have libraries like [jQuery-UI](https://jqueryui.com/), [YUI](http://yuilibrary.com/), [Bootstrap](http://getbootstrap.com/) that can be used to build web user interfaces that approach the usability of native programs. These libraries can be used in ghcjs-dom applications through the [JSC](https://github.com/ghcjs/jsc) library for interacting with the JavaScript engine. The task is to write bindings for one (or a combination) of these GUI libraries that work through `ghcjs-dom`/`jsc`.

(This task is part of the ongoing effort to make [Leksah](http://leksah.org/) easier to install and more usable in different environments)

## Source code maps

[Source maps](https://docs.google.com/document/d/1U1RGAehQwRypUTovF1KRlpiOFze0b-_2gc6fAH0KY0k/edit) allow browsers to map the running JavaScript code to the original source from which the code was compiled. It would be good to be able to quickly see what Haskell code is currently running, and to step through the code. Due to inlining, specialisation and rewrite rules, mapping will probably be imperfect, but it could greatly help users see whats going on. 

Source maps will require some modification of GHCJS internal data structures, keeping source code locations around during code generation and optimisation. Source maps for [shims](https://github.com/ghcjs/shims) should also be generated, mapping things in `lib.js` and `lib1.js` back to their original locations. Encoding the actual map can be done with the [sourcemap](http://hackage.haskell.org/package/sourcemap) package.

## Bindings for your favourite API or JavaScript library

There's a wealth of great (and even more not so great!) JavaScript libraries out there that you might want to use from Haskell code. Examples that come up often are [WebGL](http://www.khronos.org/webgl/) and [AngularJS](http://angularjs.org/). WebGL would make a good project, it's different enough from OpenGL that simply generating a JS wrapper for the [OpenGLRaw](http://hackage.haskell.org/package/OpenGLRaw) package would be highly nontrivial, if not impossible. AngularJS, on the other hand, would be harder. Because of all the interaction required, programs can end up bouncing between Haskell code and the AngularJS library all the time. It might be better to write something entirely in Haskell to replace it, instead of writing bindings.

If you plan to submit a proposal for JS library bindings, please discuss it first (GHCJS ticket, IRC `#ghcjs` on freenode, for example) so we get a good idea of what's going to be involved, which gives it a greater chance of being accepted.

### footnotes (how do i make proper footnotes?)

(\*) Notable exceptions are the lack of single precision `Float` arithmetic (implicitly upgraded to double precision), pointer emulation (`Ptr a` types and `Addr#` primitive) has some limitations since JS does not have real pointers.

(\*\*) rts-1.0 Cabal-1.19.2 aeson-0.7.0.1 array-0.5.0.0 attoparsec-0.11.1.0 base-4.7.0.0 bytestring-0.10.4.0 containers-0.5.0.0 deepseq-1.3.0.2 directory-1.2.0.2 dlist-0.6.0.1 filepath-1.3.0.1 ghc-prim-0.3.1.0 ghcjs-base-0.1.0.0 ghcjs-prim-0.1.0.0 hashable-1.2.1.0 integer-gmp-0.5.1.0 mtl-2.1.2 old-locale-1.0.0.5 pretty-1.1.1.0 primitive-0.5.2.1 process-1.2.0.0 scientific-0.2.0.1 syb-0.4.1 template-haskell-2.9.0.0 text-1.1.0.0 time-1.4.1 transformers-0.3.0.0 unix-2.7.0.1 unordered-containers-0.2.3.3 vector-0.10.9.1