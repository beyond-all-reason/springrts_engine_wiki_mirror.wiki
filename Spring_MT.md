## Spring MT

The Spring MT 94.11 release is <span style="color:#FF0000">compatible
with Spring 94.1</span>

### What is Spring MT?

Spring MT uses multithreaded asynchronous simulation (MT ASIM) to a much
higher degree than the other Spring releases. It also uses asynchronous
pathfinding (APATH). This typically translates into significantly higher
performance, depending on your hardware.

### What hardware do I need?

You need **three physical cores** to get any real benefit. A quad core
or better is recommended.

![Spring_MT_core_layout.gif](Spring_MT_core_layout.gif
"Spring_MT_core_layout.gif")

### How much faster is it?

Typically **more than 100% faster** with a quad core. Benchmarked using
Core I7 2600K, BA7.72, DeltaSiegeDry, Default pathfinder, 4x "give all".

### How can it be faster?

The simulation will run on several CPU cores, and the pathfinder may
also run on a separate core.

### How does Spring / Spring MT play together?

Spring MT includes Spring, and uses automatic engine type detection to
make it sync-compatible.

### On which servers can I play Spring MT?

Look for servers that have "Spring MT" or "MT" in the description. These
servers will send you a chat message with instructions.

### What is the downside?

The simulation may work slightly differently, possibly producing some
negative effects. There is an increased risk of threading bugs that may
cause a desync. The Default pathfinder is recommended because the QTPFS
pathfinder tends to kill the performance of Spring MT.

### Should I use MT even if I don't want to play on MT servers?

You can give it a try, the included Spring 94.11 (non-MT) version also
has automatic CPU affinity setup that may give you some more
performance.

### How do I install it?

<span style="color:#FF0000">Note: After installation, join lobby chat
room **SpringMT9411** for streamlined access to MT autohosts.</span>

**Windows complete**
:[94.11 MT + 94.11
installer](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/win32/spring_94.1-19-g1f3d930.exe)
:

  -
    [94.11 MT + 94.11
    portable](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/win32/spring_94.1-19-g1f3d930_portable.7z)

**Executables only**
Unzip both executables in the install folder of the official release.

  -
    Windows [94.11
    MT](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/win32/%7bMTsim2%7d94.1-19-g1f3d930_spring-mt.7z),
    [94.11](http://springrts.com/dl/buildbot/default/MTsim3/94.1-16-ge49de6c/win32/%7bMTsim3%7d94.1-16-ge49de6c_spring.7z).
    Linux32 [94.11
    MT](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/linux32/%7bMTsim2%7d94.1-19-g1f3d930_spring-mt-linux32-static.7z),
    [94.11](http://springrts.com/dl/buildbot/default/MTsim3/94.1-16-ge49de6c/linux32/%7bMTsim3%7d94.1-16-ge49de6c_spring-linux32-static.7z).
    <span style="color:#FF0000">Requires a
    [portable](http://springrts.com/dl/buildbot/default/master/94.1/linux32/spring_94.1_minimal-portable-linux32-static.7z)
    installation</span>
    Linux64 [94.11
    MT](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/linux64/%7bMTsim2%7d94.1-19-g1f3d930_spring-mt-linux64-static.7z),
    [94.11](http://springrts.com/dl/buildbot/default/MTsim3/94.1-16-ge49de6c/linux64/%7bMTsim3%7d94.1-16-ge49de6c_spring-linux64-static.7z).
    <span style="color:#FF0000">Requires a
    [portable](http://springrts.com/dl/buildbot/default/master/94.1/linux64/spring_94.1_minimal-portable-linux64-static.7z)
    installation</span>
    OSX64 [94.11
    MT](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/osx64/%7bMTsim2%7d94.1-19-g1f3d930_MacOSX-10.6-SnowLeopard_spring-mt.zip),
    [94.11](http://springrts.com/dl/buildbot/default/MTsim3/94.1-16-ge49de6c/osx64/%7bMTsim3%7d94.1-16-ge49de6c_MacOSX-10.6-SnowLeopard_spring.zip).
    <span style="color:#FF0000">Requires a
    [portable](http://springrts.com/dl/buildbot/default/master/94.1/osx64/spring_94.1_MacOSX-10.6-SnowLeopard.zip)
    installation</span>

**Source code**
:

  -
    [Github 94.11
    MT](https://github.com/zerver/spring/tree/1f3d930a716bb0260e8d12b7d80b8f8f0299a908)
    [Github 94.11](https://github.com/zerver/spring/tree/e49de6c299860728208ee60c2092c2131cae1363)

### How do I install it on my autohost?

**Dedicated server**

  -
    [Windows](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/win32/%7bMTsim2%7d94.1-19-g1f3d930_spring-dedicated.7z)
    [Linux32](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/linux32/%7bMTsim2%7d94.1-19-g1f3d930_spring-dedicated-linux32-static.7z)
    [Linux64](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/linux64/%7bMTsim2%7d94.1-19-g1f3d930_spring-dedicated-linux64-static.7z)
    [OSX64](http://springrts.com/dl/buildbot/default/MTsim2/94.1-19-g1f3d930/osx64/%7bMTsim2%7d94.1-19-g1f3d930_MacOSX-10.6-SnowLeopard_spring-dedicated.zip)

In **spads.conf** set masterChannel:SpringMT9411
In **spads.pl**, search for "sub cbJoinBattleRequest" and insert these
lines of code immediately after the second line (the one that starts
with "my"):

```
  if (!exists $lobby->{channels}->{$masterChannel} ||
      !exists $lobby->{channels}->{$masterChannel}->{$user}) {
    my $mtmsg = "Please note this server REQUIRES Spring MT 94.11. ".
      "Installation instructions: http://springrts.com/wiki/Spring_MT";
    sayPrivate($user,$mtmsg);
  }
```

Consider disabling spads auto update to avoid the changes being
overwritten.