# Code Overview

This is meant to get someone familiar with the plugin code. I assume you have programming experience. All the plugin code lives in the [scripting](https://github.com/splewis/csgo-multi-1v1/tree/master/scripting) directory, and [multi1v1.sp](https://github.com/splewis/csgo-multi-1v1/blob/master/scripting/multi1v1.sp) is the main plugin file.


## multi1v1/generic.sp

Mostly just miscellaneous helper functions. Some of the more useful ones provide some wrappers on cookie and menu functions, which normally only operator on strings. For example, ``SetCookieInt`` just takes an int, converts it to a string, then uses the normal ``SetClientCookie`` function.

## multi1v1/queue.sp

This provides a generic FIFO client-queue implementation. It is just a simple wrapper on an ADT array.

## multi1v1/spawns.sp

Spawn-reading related functionality, which is just the map-start and map-end functions. This is where the magic of grouping spawns into arenas happens.

## multi1v1/stats.sp

Implementation of most statistics and SQL-related things.

## multi1v1/weaponlogic.sp

Handles creating the ``guns`` menus players see. This also contains ``Weapons_MapStart``, which is responsible for reading the server's ``configs/multi1v1_weapons.cfg`` file.


## multi1v1/weaponlogic.sp

Handles creating the ``guns`` menus players see. This also contains ``Weapons_MapStart``, which is responsible for reading the server's ``configs/multi1v1_weapons.cfg`` file.

## multi1v1/roundtypes.sp

Implementation of registering, choosing, and handling round types, including calling round-type handler functions and creating the menus.

## multi1v1.sp

Where it all comes together. The code is mostly partitioned into a few sections: global variables, sourcemod forwards, events, commands, and core functions.

The core of the plugin is really in ``Event_OnRoundPreStart`` and ``Event_OnRoundPostStart``, which are responsible for placing players into the appropriate arenas, and deciding what round type will be played in each.

Another important section is ``Timer_CheckRoundComplete``, which is responsible for checking if the round can safely be early-ended. (e.g., if all the arenas are finished, we can terminate the round early)
