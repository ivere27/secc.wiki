```bash
$ git clone https://github.com/nodejs/node.git 
$ cd node
$ #make distclean
$ SECC_ADDRESS=192.168.10.9 SECC_CACHE=0 DEBUG=* SECC_LOG=/tmp/secc.log \
CC=/path/to/secc/bin/clang CXX=/path/to/secc/bin/clang++ ./configure
$ SECC_ADDRESS=192.168.10.9 SECC_CACHE=0 DEBUG=* SECC_LOG=/tmp/secc.log \
CC=/path/to/secc/bin/clang CXX=/path/to/secc/bin/clang++ make -j16
```

DEBUG and SECC_LOG env are optional