The Oktopus Controller uses the MongoDB in a Docker container.

# Docker Container

Official Docker Image: https://hub.docker.com/_/mongo

Information about Docker and MongoDB container can be found [here](https://www.mongodb.com/resources/products/compatibilities/docker).

# mongosh

_mongosh_ is a shell tool that can be used to inspect the DB

~~~~~
msm@ubuntu-22-04-lts-template:~/Projects/oktopus/deploy/compose$ mongosh
Current Mongosh Log ID:	67ad43affdff20c926544ca6
Connecting to:		mongodb://127.0.0.1:27017/?directConnection=true&serverSelectionTimeoutMS=2000&appName=mongosh+2.3.8
Using MongoDB:		8.0.4
Using Mongosh:		2.3.8

For mongosh info see: https://www.mongodb.com/docs/mongodb-shell/

------
   The server generated these startup warnings when booting
   2025-02-12T23:13:08.986+00:00: Using the XFS filesystem is strongly recommended with the WiredTiger storage engine. See http://dochub.mongodb.org/core/prodnotes-filesystem
   2025-02-12T23:13:10.820+00:00: Access control is not enabled for the database. Read and write access to data and configuration is unrestricted
   2025-02-12T23:13:10.821+00:00: For customers running the current memory allocator, we suggest changing the contents of the following sysfsFile
   2025-02-12T23:13:10.821+00:00: For customers running the current memory allocator, we suggest changing the contents of the following sysfsFile
   2025-02-12T23:13:10.821+00:00: We suggest setting the contents of sysfsFile to 0.
   2025-02-12T23:13:10.821+00:00: Your system has glibc support for rseq built in, which is not yet supported by tcmalloc-google and has critical performance implications. Please set the environment variable GLIBC_TUNABLES=glibc.pthread.rseq=0
   2025-02-12T23:13:10.821+00:00: vm.max_map_count is too low
   2025-02-12T23:13:10.821+00:00: We suggest setting swappiness to 0 or 1, as swapping can cause performance problems.
------

test>
~~~~~