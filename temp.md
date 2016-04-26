* patch for secc developers who want to test secc-client/secc-daemon in one pc.

settings.json
```diff
   "experimental" : {
-    "allowLocalDaemon" : false
+    "allowLocalDaemon" : true
   }
 }
```