## Location

`messages.lua` is a file in the `Gamedata/` directory of a Spring Game.

## Purpose

This file defines what messages are shown when a player dies.

## Source

The engine source code which parses the data from this file is viewable
here:

  -
## Details

In the message string `%i` is replaced with the player's team number and
`%s` is replaced with the player's name.

## Example

### Single Message

Example taken from Air Raid:

<code>

    return {
      "Player %i(%s) is down!"
    }

</code>

### Multiple Messages

Example taken from [zeroK](http://code.google.com/p/zero-k/). One
message is picked from the list at random.

<code>

    local messages = {
      [ [[Team%i(%s)_is_no_more|Team%i(%s) is no more]] ] = {
        "Team%i (%s) has been obliterated",
        "Team%i (%s) has been liquidated",
        "Team%i (%s) has been eradicated",
        "Team%i (%s) has been terminated",
        "Team%i (%s) has bowed out",
        "Team%i (%s) has gone to a better place",
        "Team%i (%s) beheld Satan as he fell from heaven LIKE LIGHTNING!",
        "Team%i (%s) is out of existence",
        ...
        },
    }
    return messages

</code>

[Category:gamedata](Category:gamedata "wikilink")