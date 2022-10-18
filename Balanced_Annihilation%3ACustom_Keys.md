[category:Balanced
Annihilation](category:Balanced_Annihilation "wikilink") **[\<--Back to
Balanced Annihilation](Balanced_Annihilation "wikilink")**

## Customizing keyboard shortcuts

Open and read UIKeys.txt, much more complete and informative than this
page.

There are several categories of keys in Spring that can be customized.

### Unit Action Keys

These are keys that control unit actions. They're all listed in the
README found in the docs folder of your Spring installation.

These keys are hardcoded and cannot be changed. While a unit is
selected, 'A' will always issue an attack order and 'M' will always
issue a move order. You can still bind the key to something else in
uikeys.txt or the Selection Keys Editor, but your binding will only work
when you don't have any units selected.

### User Interface keys

Many key bindings related to the user interface can be edited through
the **uikeys.txt** file found in Spring folder. You should be able to
work out the format by skimming it, it's fairly simple. Key bindings
load upon game start, and can't be changed in middle of the game.

A few keys related to the UI can't be changed:

\- Mouse button functions.

\- Behaviour of shift/control

\- Behaviour of shift/control Middle mouse button.

The correct way to bind keys is to put single-quotes around letter keys,
like this:

*bind 'x' mouse3*

You can also comment out any bind to quickly disable it by putting "//"
before it:

*//bind home increaseViewRadius*

Function keys and some other keys don't need single quotes. They're
listed in the "Special Bindable Keys" list, below.

<table>
<tbody>
<tr class="odd">
<td><p>Special Bindable Keys:</p>
<table>
<tbody>
<tr class="odd">
<td><p><strong>Function</strong></p>
<ul>
<li>Home</li>
<li>End</li>
<li>insert</li>
<li>delete</li>
<li>space</li>
<li>f1-f12</li>
<li>esc</li>
<li>`</li>
<li>Ã‚Â§</li>
<li>enter</li>
<li>backspace</li>
<li>pause</li>
<li>pageup</li>
<li>pagedown</li>
</ul></td>
<td><p><strong>Modifiers</strong></p>
<ul>
<li>ctrl</li>
<li>Shift</li>
</ul>
<p><strong>Arrow</strong></p>
<ul>
<li>Up</li>
<li>Down</li>
<li>Left</li>
<li>Rigth</li>
</ul></td>
</tr>
</tbody>
</table></td>
</tr>
</tbody>
</table>

### Selection keys

Im sure you do remember Control C key. Or Control Z.

Well these keys, as all that are related to "selected units" are now
fully editable.

i.e. You can map a key to do the same as Control C BUT without the
"center on commander" part.

This offers tremendous flexibility and enhaces control and gameplay to
pro levels.

Look at [this
thread](http://taspring.clan-sy.com/phpbb/viewtopic.php?t=2190) to learn
more on editing these selection keys through selectioneditor.exe.

**[\<--Back to Balanced
Annihilation](Balanced_Annihilation "wikilink")**