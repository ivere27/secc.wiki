```bash
$ sudo docker pull secc/scheduler
$ sudo docker pull secc/daemon

$ sudo docker run -it -p 10509:10509 -d secc/scheduler
$ sudo docker run -it -p 10508:10508 \
--env SECC_ADDRESS=192.168.10.9 \
--env SECC_EXPOSE_ADDRESS=192.168.10.9 \
--env SECC_EXPOSE_PORT=10508 -d secc/daemon
```