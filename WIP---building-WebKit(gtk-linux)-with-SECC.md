Scheduler / Daemon / Client

```bash
sudo apt-get install clang
git clone https://github.com/ivere27/secc.git /path/to/secc
git clone git://git.webkit.org/WebKit.git /path/to/webkit

cd /path/to/webkit/Tools/gtk
./install-dependencies

cd /path/to/webkit/Tools/Scripts
NUMBER_OF_PROCESSORS=16 SECC_ADDRESS=192.168.10.6 SECC_CACHE=1 \
DEBUG=* SECC_LOG=/tmp/secc.log SECC_CMDLINE=1 \
CC=/path/to/secc/bin/clang CXX=/path/to/secc/bin/clang++ ./update-webkitgtk-libs

NUMBER_OF_PROCESSORS=16 SECC_ADDRESS=192.168.10.6 SECC_CACHE=1 \
DEBUG=* SECC_LOG=/tmp/secc.log SECC_CMDLINE=1 \
CC=/path/to/secc/bin/clang CXX=/path/to/secc/bin/clang++ ./build-webkit --gtk --release

#rm -rf ../../WebKitBuild/Debug/
#rm -rf /tmp/secc.log
tail -f /tmp/secc.log
```