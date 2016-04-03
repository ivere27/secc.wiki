* patch for secc developers who want to test secc-client/secc-daemon in one pc.
```diff
diff --git a/lib/daemonmanager.js b/lib/daemonmanager.js
index 330a4a3..e411f1e 100644
--- a/lib/daemonmanager.js
+++ b/lib/daemonmanager.js
@@ -85,7 +85,7 @@ DaemonManager.prototype.getCandidateDaemonIds = function(job, archiveInfo) {
     if (daemon.system.arch !== job.systemInformation.arch) continue;
 
     //pass same daemon. mask only for test purpose.
-    if (job.systemInformation.hostname === daemon.system.hostname) continue;
+    //if (job.systemInformation.hostname === daemon.system.hostname) continue;
 
     if (daemon.jobs < daemon.maxJobs) { //(daemon.maxJobs - 2)
       candidate[daemonId] = {cross : false, archiveId : archiveInfo.archiveId};
```