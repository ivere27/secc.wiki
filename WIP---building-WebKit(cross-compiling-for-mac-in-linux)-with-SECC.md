1. check Apple Clang's version and triple in mac
```sh
$ clang --version
Apple LLVM version 7.3.0 (clang-703.0.29)
Target: x86_64-apple-darwin15.3.0
Thread model: posix
InstalledDir: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin

$ clang -dumpmachine
x86_64-apple-darwin15.3.0
```
2. install a proper clang/llvm in linux - ubuntu : http://llvm.org/apt/
> ex) clang-3.8 for OS X El Capitan(x86_64-apple-darwin15.3.0)
3. create and upload a compiler archive to the scheduler in linux
```sh
$ cd /path/to/secc/tool
$ ./secc-upload-archive.js --clang /usr/bin/clang-3.8 /usr/bin/clang++-3.8 ./secc-create-archive-linux.js http://172.17.42.1:10509
$ ./secc-archive-manager.js http://172.17.42.1:10509 addTarget 5f2ea2e483c123bbe35ab29c40c8040c5e05e336 x86_64-apple-darwin15.3.0
```
4. add the triple to the compiler archive
```sh
$ cd /path/to/secc/tool
$ ./secc-archive-manager.js http://172.17.42.1:10509 addTarget 5f2ea2e483c123bbe35ab29c40c8040c5e05e336 x86_64-apple-darwin15.3.0
```
5. set 'cross' to 'true' in mac for cross compiling
```diff
diff --git a/settings.json b/settings.json
index ee79077..f90d621 100644
--- a/settings.json
+++ b/settings.json
@@ -2,9 +2,9 @@
   "clientRemark" : "secc",
   "client" : {
     "cache" : true,
-    "cross" : false,
+    "cross" : true,
     "scheduler" : {
-      "address" : "127.0.0.1",
+      "address" : "172.17.42.1",
       "port" : 10509
     }
   },
@@ -36,4 +36,4 @@
   "experimental" : {
     "allowLocalDaemon" : false
   }
-}
\ No newline at end of file
+}
```
6. apply an work-around patch for SECC in mac
> IDEBuildOperationMaxNumberOfConcurrentCompileTasks = NUMBER_OF_PROCESSORS = -jX
```diff
diff --git a/Tools/Scripts/build-jsc b/Tools/Scripts/build-jsc
index 31f60ef..d090364 100755
--- a/Tools/Scripts/build-jsc
+++ b/Tools/Scripts/build-jsc
@@ -100,6 +100,10 @@ if ($forceCLoop) {
     $ftlJIT = 0;
 }
 
+push @options, "CC=/path/to/secc/bin/clang";
+push @options, "CXX=/path/to/secc/bin/clang++";
+push @options, "-IDEBuildOperationMaxNumberOfConcurrentCompileTasks=16";
+
 if (isCMakeBuild()) {
     $cmakeArgs .= $forceCLoop ? " -DENABLE_JIT=OFF" : " -DENABLE_JIT=ON";
     $cmakeArgs .= $ftlJIT ? " -DENABLE_FTL_JIT=ON" : " -DENABLE_FTL_JIT=OFF";
diff --git a/Tools/Scripts/build-webkit b/Tools/Scripts/build-webkit
index 088a457..5185808 100755
--- a/Tools/Scripts/build-webkit
+++ b/Tools/Scripts/build-webkit
@@ -162,6 +162,11 @@ if (!isIOSWebKit() && !-d "WebKitLibraries") {
 
 my @options = ();
 
+push @options, "CC=/path/to/secc/bin/clang";
+push @options, "CXX=/path/to/secc/bin/clang++";
+push @options, "-IDEBuildOperationMaxNumberOfConcurrentCompileTasks=16";
+
+
 if (isAppleMacWebKit()) {
     push @options, XcodeOptions();
     sub option($$$)
```
7. build-webkit or build-jsc
```sh
$ cd /path/to/webkit/Tools/Scripts
$ rm -rf ../../WebKitBuild
$ ./build-webkit
```