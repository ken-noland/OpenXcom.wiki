Version 0.1

*  Unified Lua API
*  C++ side
    *  ~Ability to call a Lua script, if optionally provided, and allow it to register for callbacks.~
    *  ~Ability to bind member functions, static functions and lambdas to callable Lua functions.~
    *  ~Ability to register callbacks that are exposed to the Lua side. Lua can then register for those callbacks and then receive the parameters.~
        *  ~Simple callbacks - callbacks that execute for every mod in-game that has registered a Lua function to call back to.~
        *  Accumulator callbacks - callbacks that take a default value, modify it, then pass it on to the next accumulator or to the game itself. (not yet fully tested)
    *  ~Ability to bind function getters and setters as table properties in Lua~
    *  Ability to bind plain old data to table properties in Lua




