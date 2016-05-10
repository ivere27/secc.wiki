# Benchmarking the Icecc
## How to select a daemon
* Step 1. Check the preferred Host
 - If client want to pick specific daemon, scheduler look for that one first
 - It usually used at test mode
 - In this condition, there is no more selecting job process 

* Step 2. Check the daemon's stats
 - If it is impossible to get all daemon's stats like usage of CPU rate, scheduler take one randomly
 - In this condition, there is no more selecting job process 

* Step 3-1. Check the daemon's job size
 - Check the daemon can has job
 - If the daemon can't has job, scheduler stop checking and find a next daemon

* Step 3-2. Check the daemon's loaded CPU info
 - Check the CPU's loaded information such as userLoad, sysLoad, niceLoad, idleLoad
 - If the daemon has over load, scheduler stop checking  and find a next daemon

* Step 3-3. Check whether daemon can install job
 - If the daemon has incompatible architecture or busy installing, scheduler stop checking and find a next daemon

* Step 3-4. Check available chroot 
 - If it is unavailable chroot, scheduler stop checking and find a next daemon

* Step 3-5. Check remote allowed
 - If daemon isn't local and not allow to remote access, scheduler stop checking and find a next daemon

* Step 4-1. Check whether daemon already got the environment
 - If daemon has already got the environment for compile job, scheduler take one
 - In this condition, there is no more selecting job process

* Step 4-2. Check whether daemon has history of compile this job
 - If daemon has history of compile this job, scheduler take one
 - In this condition, there is no more selecting job process

* Step 4-3. Select the best preload daemon
 - Scheduler take best preload deamon
