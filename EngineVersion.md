# Spring Engine Version Explained

## Stable

The current stable version is **** (see [the Wiki
template](Template:EngineVersion:Stable "wikilink")), while the synced
part is ****. If you do not know what **sync** refers to in spring, you
may read: <http://springrts.com/wiki/Syncing_System>

## Parts

names:
**<font color="#FF0000">Major</font>.<font color="orange">Minor</font>.<font color="#EEEE00">Patchset</font>
<font color="#00DD00">(Additional)</font>**

example:
**<font color="#FF0000"></font>.<font color="orange"></font>.<font color="#EEEE00"></font>
<font color="#00DD00">(0.82.7-22-gb98590d Headless Sync-Debug)</font>**

**<font color="#FF0000">Major</font>**

You may think of these as a milestones. Big feature sets get introduced
in these.

**<font color="orange">Minor</font>**

Mostly (bigger) bug-fixes, including synced ones.

**<font color="#EEEE00">Patchset</font>**

Minor, non sync-changing bug-fixes.

**<font color="#00DD00">Additional</font>**

This contains everything that further specifies a build, but would not
fit into a fixed version scheme, like indicator strings for special
builds, or the exact SCM commit. It may be empty. As this part is
specific to a binary, it usually omitted when specifying a spring
version. It can be found in the main log.

[Category:Engine Dev](Category:Engine_Dev "wikilink")