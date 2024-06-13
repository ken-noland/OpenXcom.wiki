## Version 0.1

*  Unified Lua API
*  C++ side
    *  ~Ability to call a Lua script, if optionally provided, and allow it to register for callbacks.~
    *  ~Ability to bind member functions, static functions and lambdas to callable Lua functions.~
    *  ~Ability to register callbacks that are exposed to the Lua side. Lua can then register for those callbacks and then receive the parameters.~
        *  ~Simple callbacks - callbacks that execute for every mod in-game that has registered a Lua function to call back to.~
        *  Accumulator callbacks - callbacks that take a default value, modify it, then pass it on to the next accumulator or to the game itself. (not yet fully tested)
    *  ~Ability to bind function getters and setters as table properties in Lua~
    *  Ability to bind plain old data to table properties in Lua

For the "Unified Lua", we want to be able to access and modify the game contents itself. At the moment, we are focusing on a table structure like this:

 *  game
    *  bases
        *  soldiers
        *  crafts
        *  stores
    *  regions
    *  countries
 * ui

It's worth noting that for version 0.1, we are missing several key things that we currently have not investigated enough to really have a solid plan for. Things like battlescape access and modification, rules editing, and many more are things we want to do.

## Version 0.2

* Expansion of the Lua API to wrap things like geoscape, battlescape and more
* Ability to intercept and modify rules
* Complete rewrite of the graphics in order to rip out SDL1.2 completely from the project.
    * Native Android support
* Nightly builds and release tags
