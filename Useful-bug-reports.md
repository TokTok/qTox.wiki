There is plenty of information on the internet how to do that, thus this entry focuses mainly on providing links to that material and specific to qTox stuff.

## READ IT.
http://www.chiark.greenend.org.uk/~sgtatham/bugs.html



## qTox specific stuff
* if it's about problem that involves **hardware**, **include info** about your hardware.
* include info about your OS. If problem happens across multiple OSes, include that info.
* include content, or file ``qtox.log``. You'll find it in ``~/.config/tox/`` on UNIX-like OSes, or in ``%APPDATA\tox\`` on Windows. **Don't paste it in issue directly, use pastebin** and provide in issue link to paste/file.
* Is the EchoBot working? (working means: EchoBot comes online (green) after 10 sec. to 3 minutes. You can start a voice (or video) call and get everything you say with 1-2 seconds delay back echoed)
 (EchoBot's TOX ID: 76518406F6A9F2217E8DC487CC783C25CC16A15EB36FF32E335A235342C48A39218F515C39A6  - add ID as friend)


### Linux
If you are using qTox on Linux and your problem involves qTox crashing, most useful info would be to provide backtrace. Providing backtrace once may not be enough, since developer might or might not be able to fix problem at first try.

To get it, you will need to use [gdb](https://www.gnu.org/software/gdb/), which should be available for your distro. Also you will need to use latest debug build of qTox. Binaries are available, but you don't have to use them if you know how to compile qTox with debugging symbols included.

<b>How to get backtrace</b>

\1. Download debug build of qTox: [32 bit](https://jenkins.libtoxcore.so/job/qTox-linux-i686-debug/lastSuccessfulBuild/artifact/qt/qtox.xz) or [64 bit](https://jenkins.libtoxcore.so/job/qTox-linux-amd64-debug/lastSuccessfulBuild/artifact/qt/qtox.xz)

\2. Extract binary:
```
$ unxz qtox.xz
```

\3. Launch binary under gdb:
```
$ gdb ./qtox
```

\4. When gdb prompt will appear, launch qTox and make it crash:
```
(gdb) run
```

\5. When qTox will crash, get backtrace:
```
(gdb) backtrace
```

\6. Get even more info:
```
(gdb) thread apply all backtrace full
```
or in short:
```
(gdb) t a a bt f
```

\7. Paste backtrace in [gist](https://gist.github.com/), or in some other persistent pastebin and provide link to it in ``Additional info`` section of your bug report.

\8. After you finish working with gdb, you may want to close it with ``quit``.

## general tips
* If your English is not very good, you may want to include beside text in English text in your native language, so that someone else could translate it into better English. **Always include text in English**.

## template
Use it as whole or only applicable sections when reporting bugs. Don't forget to remove not needed parts ``;)``
```
Description:

Info:
OS: Win / OS X / Linux (include version and / or distro)
Hardware: 
…

Reproducible: Always / Almost always / Sometimes / Rarely / Couldn't reproduce


Steps to reproduce:
1. 
2. 
3. 
…


What happened:


What should happen:


Additional info:
(links, images, etc go here)
```

If you're using multiple embedded images, make sure to put description for every image, preferably using format:
```

====
++++++++
+IMAGE1+
++++++++
↑ *muh image 1*

++++++++
+IMAGE2+
++++++++
↑ *muh image 2*
```

====
If you think that some information should be included on this page, feel free to either put it in here, or indicate in other way that it should be here.