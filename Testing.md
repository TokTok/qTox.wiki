## Regression testing

Resource: http://wiki.winehq.org/RegressionTesting

I've based steps below on assumption that one did read link above ↑, even though it's not about qTox.

Differences and general tips.

* Provided that you have [needed dependencies](https://github.com/tux3/qTox/blob/master/INSTALL.md#dependencies) all that you need to compile qTox is:
```bash
$ qmake && make
```
It ↑ will create ``qtox`` binary in your qTox directory. You may want to use more than 1 core when compiling, e.g. to use 4 threads:
```bash
$ qmake && make -j4
```

* For compiling with `ccache`, you'll need to have it properly installed, so `which g++` reports for `ccache` binary or just add `QMAKE_CXX="ccache g++"` to your `qmake` command, i.e.:
```bash
$ qmake QMAKE_CXX="ccache g++"
```

* Before issuing ``git bisect`` ``good`` / ``bad``, you should clear changed files. It will remove also compiled binary:
```bash
$ make clean && git checkout -f
```

* To prevent damaging your Tox profile / history, you may want to make qTox use temporary profile. Thus create temporary directory where it'll be stored:
```bash
$ mkdir -p /tmp/.config/tox && touch /tmp/.config/tox/profile.tox
```
and then make qTox use it when launching from compiled binary:
```bash
$ HOME="/tmp/" ./qtox -p profile
```