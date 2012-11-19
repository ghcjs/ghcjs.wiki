Gen2 is the new, high performance, code generator for GHCJS, that will hopefully eventually replace `trampoline`. A lot of work remains (some of it is not specific to Gen2). Feel free to add more points or claim some if you want to work on any of them:

1. JMacro improvements/fixes (unassigned)
    - `x.length-1` is parsed/printed as `x.length(-1)`
    - operator `-=` doesn't work
    - add missing `ToJExpr` instances for `Ident` and `JVal`
    - empty case statements, like: `case 1: case 2: somestat();` cause parser problems
    - no direct way to declare a variable with a specific name: `x :: String, [jmacro| var \`(x)\`; y \`(x)\` |]`
    - get Gershom to release a version with the improvements before Gen2 is released.
2. Generator cleanups/fixes (luite)
    - Cleanup of object information tagging (done)
    - Finish GC to collect objects from the static heap
    - Improve generational GC's promotion strategy (delay promoting until object survives 2 minor GC)
3. Generator functionality (luite)
    - Add implementation for missing parts in `Gen2.Generator`, like letrec
    - implement more primops
    - threading/exception handling (longer term goal)
    - add array primitives based on arraybuffers, possible fallback to nontyped for IE9 later
4. Linker improvements (luite)
    - external file format to specify function-level dependencies? (done)
    - extend linker to support Gen2 (done)
    - keep memory usage of new linker in check (3.5GB is too much) (done)
    - implement lazy loading or bundles for new linker?
5. Optimizer (unassigned)
    - add optimizer passes to remove unnecessary assignments `var x = y; var z = x;` -> `var z = y;`
    - dataflow analysis to update `hp` and `sp` only once per function call (closure doesn't do this)
    - optimize register/stack: remove push/store if we know that the same value is already there
    - optimize stack frame layout: try to avoid repushes by reordering variables
    - if function calls itself directly, avoid going through the trampoline but convert to local loop (a limited number of times, to keep thread scheduling working)
    - can we use Hoopl for this, perhaps folding over the (JMacro) AST with uniplate or lens is better?
6. Testing and test suite (hamish)
    - Get basic test suite running (tests from GHC suite, specific GHCJS tests)
    - include some benchmarks in tests (or just performance statistics for all of them) to catch performance regressions
    - add Travis-ci ( http://travis-ci.org ), possibly add tests/automatic builds for 3rd party libs
    - make sure that existing Gen2 RTS and GC tests run in the test suite (luite)
7. Standalone/integrated compiler usability
    - Try to get standalone working with GTK
    - See if Yesod devel server needs to be changed to support the standalone build
    - simple development thing that can recompile files automatically when hs file changed?
8. Cool demonstrations and example projects
    - FRP is hot, realtime too, some simple action game?
    - some `traditional` web application, interact with jquery-ui, do some client-server requests?
    - example for major web frameworks (yesod, snap?) that includes both ghcjs and native (server-side) code
9. RTS support code
    - write some arbitrary precision integer library that uses the same representation as GMP