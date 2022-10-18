pr-downloader is a console cross-platform download tool for spring. it
can download games and maps supporting currently all main download
systems, including [rapid](rapid "wikilink"),
[plasma](plasma "wikilink") and [upq](upq "wikilink").

# download

binaries of pr-downloader are included in the static builds of spring:
<https://springrts.com/dl/buildbot/default/develop/>

# compile

## install depencies on debian

` sudo apt-get install -y gcc-4.7 g++-4.7 cmake libcurl4-openssl-dev libjsoncpp-dev \`
` libboost-thread1.55-dev libboost-system1.55-dev libboost-filesystem1.55-dev spring libjsoncpp-dev \`
` liblua5.1-0-dev libzip-dev zlib1g-dev`

## run compile instructions

`  cmake .`
`  make`

# usage

    pr-downloader 0.7-1-g4aeb062
    Usage: pr-downloader
    --rapid-download <name>
    --rapid-validate
    --dump-sdp <name>
    --plasma-download <name>
    --http-download <name>
    --http-search <name>
    --download-map <name>
    --download-game <name>
    --download-engine <name>
    --filesystem-writepath <name>
    --help
    --version

## download the latest version of zero-k

`pr-downloader zk:stable`

## download a map

`pr-downloader DeltaSiegeDry`

## download the engine

` pr-downloader --download-engine  `

## PR-Downloader Frontend (Windows only)

[Easy to use Batch UI for PR-Downloader (windows
only)](https://drive.google.com/folderview?id=0B25BbZxm93S9T0syUlBwVUUyM2M&usp=sharing)

Must be extracted next to pr-downloader.exe

## Bugs

Please report bugs to the [official bug
tracker](https://github.com/spring/pr-downloader/issues).

[Category: Download_Systems](Category:_Download_Systems "wikilink")