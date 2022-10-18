Spring 92.0 will contain a simple map generator. To test it, spring has
to be started with a script.txt which contains the line:

<code>

    [GAME]
    MapSeed=123;

</code>

Where 123 can be replaced with any number to generate another map.
MapName should not be present in script.txt

The generated map will be fairly generic map, aimed at TA-like mods. It
currently takes into account the amount of players and the allies.

Future work will add lua bindings, allowing maps to be generated from
lua. This way, mods could supply their own map generator.

for details see:

  -
  - <https://github.com/MadrMan/spring/commits/mapgen>

[Category: Development](Category:_Development "wikilink")