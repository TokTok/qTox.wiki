# Documented issues regarding qTox v1.7.0 install/compilation on Debian 8.6 (jessie)

It has been reported and documented that compiling qTox 1.7 on Debian 8.6 runs into a few dependency problems:

1. First off, the needed qt5-related compilation packages require a jessie-stable (not a backport or newer) version of the Mesa driver to be installed. Watch out for this, and use 'aptitude' to graciously downgrade to a stable 'Mesa' version if required.

2. The required [ffmpeg/libswscale4 (jessie-sid)](https://packages.debian.org/sid/libswscale4) package is currently provided only in Debian's [sid/unstable] and [stretch/testing] branches. The current Debian 8.6 stable branch contains only a metapackage named 'libswscale4-dev' which points to the 'ffmpeg/libav' package, and consequently [crashes 'make' when compiling](https://gist.github.com/rcornea/51c463bdbbbdebed22ad30e14f5e567a) qTox 1.7 from source. This may be resolved via a workaround, by manually pointing the 'make' script to the sid/stretch version of the libswscale4 library.  
    It has also been suggested that compiling the 'ffmpeg' package from source would resolve the issue, as this error seems to stem from Debian's incorrect packaging of ffmpeg.