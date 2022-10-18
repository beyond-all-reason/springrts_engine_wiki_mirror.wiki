# Spring Engine Testing Release

Current test version:  ()

## Get It

### [SpringLobby](SpringLobby "wikilink")

Go to Tools-\>Download Archives, then enter

` engine:spring  ``   `

Click ok.

### [pr-downloader](pr-downloader "wikilink")

easiest way is by using pr-downloader (which is included into spring)

`pr-downloader --download-engine "``   ``"`

### Windows

<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="Distributions-windows.png" title="Image:Distributions-windows.png" alt="Image:Distributions-windows.png" /><figcaption>Image:Distributions-windows.png</figcaption>
</figure></td>
<td><ul>
<li>[<a href="https://springrts.com/dl/buildbot/default/">https://springrts.com/dl/buildbot/default/</a>//win32/spring__win32.exe installer]</li>
<li>[<a href="https://springrts.com/dl/buildbot/default/">https://springrts.com/dl/buildbot/default/</a>//win32/spring__win32-minimal-portable.7z portable] (Lobby not included)</li>
<li>[<a href="https://springrts.com/dl/buildbot/default/">https://springrts.com/dl/buildbot/default/</a>//win32/ whole build]</li>
</ul></td>
</tr>
</tbody>
</table>

### Linux

<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="Tux-G2.png" title="Image:Tux-G2.png" alt="Image:Tux-G2.png" /><figcaption>Image:Tux-G2.png</figcaption>
</figure></td>
<td><ol>
<li><strong>get the source</strong>
<ol>
<li>creating the repo (first time only):<br />
<code>git clone </code><a href="git://github.com/spring/spring.git"><code>git://github.com/spring/spring.git</code></a><code> spring_src</code></li>
<li>update to latest sources:<br />
<code>cd spring_src &amp;&amp; git fetch &amp;&amp; git checkout </code></li>
</ol></li>
<li><strong>build</strong> by following the <a href="Building_Spring_on_Linux" title="wikilink">build from source</a> guide, or in short:<br />
<code>cmake -G "Unix Makefiles" . &amp;&amp; make spring &amp;&amp; sudo make install-spring</code></li>
</ol></td>
</tr>
</tbody>
</table>

### static builds

as alternative you can try the one of the linux static builds:

  - \[<https://springrts.com/dl/buildbot/default/>//linux32/spring_%7b%7d_minimal-portable-linux32-static.7z
    static linux build (32 bit)\]

<!-- end list -->

  - \[<https://springrts.com/dl/buildbot/default/>//linux64/spring_%7b%7d_minimal-portable-linux64-static.7z
    static linux build (64 bit)\]

### Mac OS X

<table>
<tbody>
<tr class="odd">
<td><figure>
<img src="Distributions-mac-2.png" title="Image:Distributions-mac-2.png" alt="Image:Distributions-mac-2.png" /><figcaption>Image:Distributions-mac-2.png</figcaption>
</figure></td>
<td><p>[<a href="https://springrts.com/dl/buildbot/default/">https://springrts.com/dl/buildbot/default/</a>//osx64/spring_%7b%7d_MacOSX-10.6-SnowLeopard.zip <strong>App Bundle</strong>] (tested on 10.6 Snow-Leopard only)</p>
<p>In case the above fails, check out <a href="Spring_on_MacOSX" title="wikilink">alternative ways</a>.</p></td>
</tr>
</tbody>
</table>

## Lobby

Make sure your lobby client is configured to use the correct spring
binary & unitsync\! On Linux, this will usually be
*/usr/local/bin/spring* & */usr/local/lib/libunitsync.so*.

Use one of the test lobby servers (recommended):

  - *lobby1.springlobby.info:8200*
  - *lobby2.springlobby.info:8200*

Or alternatively, configure your lobby so it does not insist using the
release version of the engine:

  - SpringLobby: set `DisableVersionCheck=1` in *springlobby.conf*
  - TASClient: press CTRL+SHIFT+F6 and enable "Ignore server version
    incompatibility"

## Bugs and issues

Report on [Mantis](https://springrts.com/mantis/). Remember to upload
[infolog.txt](infolog.txt "wikilink") if you crash\!

## Changelog

For changes please look into the
\[<https://github.com/spring/spring/blob/>/doc/changelog.txt Change
Log\] or the \[<https://github.com/spring/spring/compare/>... diff log\]
for details.

See the topmost for changes to the upcoming version.

[Category: Development](Category:_Development "wikilink")