log file for the spring rts engine

## windows

Usually in MyDocuments\\My Games\\Spring\\infolog.txt or next to
spring.exe when installed in portable mode.

## linux

can be found in \~/.config/spring/infolog.txt

# How to share it

[paste.springfiles.com](http://paste.springfiles.com) is a good site.

# incomplete or empty logfile?

In some cases the file is sometimes [incomplete or
empty.](http://springrts.com/mantis/view.php?id=2796) To get a complete
log you can try to direct stdout to a file:

**On a Mac:** `./spring &> infolog_full.txt`

**On Windows:** `spring.exe > infolog_full.txt`

In [settings](springrc "wikilink"), set **LogFlushLevel=0**

[Category:Development](Category:Development "wikilink")