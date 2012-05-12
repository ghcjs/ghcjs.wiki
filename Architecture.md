# GHC JS Architecture #

Assorted notes on the GHC/JS architecture and inner
workings. Hopefully will grow into a concise description. 

## High level workflow ##

GHC/JS compiles Haskell modules to JavaScript by, first, invoking the
GHC API to compile haskell to the STG representation, then it
translates this representation into JavaScript code. Each module is
compiled in a different JavaScript file (.js). The JavaScript modules
are then linked as .jsexe files (JavaScript) and minified using the Google
Closure Compiler. 

## Relevant pointers to the source code ##

* Compiler/Main.hs
* Generator/TopLevel.hs
* Generator/Core.hs
