The Oktopus Controller uses the MongoDB in a Docker container.

# Docker Container

Official Docker Image: https://hub.docker.com/_/mongo

Information about Docker and MongoDB container can be found [here](https://www.mongodb.com/resources/products/compatibilities/docker).

# mongosh

_mongosh_ is a shell tool that can be used to inspect the DB. Documenation for this tool may be found at [this location](https://www.mongodb.com/docs/mongodb-shell/).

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

## mongosh Help

Use the "help" command at the "test>" prompt to list the mongosh capabilities.

~~~~~
test> help

  Shell Help:

    use                                        Set current database
    show                                       'show databases'/'show dbs': Print a list of all available databases.
                                               'show collections'/'show tables': Print a list of all collections for current database.
                                               'show profile': Prints system.profile information.
                                               'show users': Print a list of all users for current database.
                                               'show roles': Print a list of all roles for current database.
                                               'show log <type>': log for current connection, if type is not set uses 'global'
                                               'show logs': Print all logs.

    exit                                       Quit the MongoDB shell with exit/exit()/.exit
    quit                                       Quit the MongoDB shell with quit/quit()
    Mongo                                      Create a new connection and return the Mongo object. Usage: new Mongo(URI, options [optional])
    connect                                    Create a new connection and return the Database object. Usage: connect(URI, username [optional], password [optional])
    it                                         result of the last line evaluated; use to further iterate
    version                                    Shell version
    load                                       Loads and runs a JavaScript file into the current shell environment
    enableTelemetry                            Enables collection of anonymous usage data to improve the mongosh CLI
    disableTelemetry                           Disables collection of anonymous usage data to improve the mongosh CLI
    passwordPrompt                             Prompts the user for a password
    sleep                                      Sleep for the specified number of milliseconds
    print                                      Prints the contents of an object to the output
    printjson                                  Alias for print()
    convertShardKeyToHashed                    Returns the hashed value for the input using the same hashing function as a hashed index.
    cls                                        Clears the screen like console.clear()
    isInteractive                              Returns whether the shell will enter or has entered interactive mode

  For more information on usage: https://docs.mongodb.com/manual/reference/method
~~~~~

## Oktopus Controller Databases

~~~~~
test> show dbs
account-mngr  108.00 KiB
adapter       108.00 KiB
admin          40.00 KiB
config        108.00 KiB
general        12.00 KiB
local          72.00 KiB
~~~~~

### Adapter Tables

~~~~~
test> use adapter
switched to db adapter
adapter> show tables
devices
adapter>
~~~~~

# Controller Software

## MongoDB Source

 * <project_dir>/backend/services/mtp/adapter/internal/db/
 * <project_dir>/backend/services/mtp/adapter/internal/reqs
 * <project_dir>/backend/services/controller/internal/db
 * <project_dir>/backend/services/controller/internal/api

## MongoDB Go Driver

Oktopus Controller uses the [MongoDB Go Driver](https://github.com/mongodb/mongo-go-driver) library.

Package include:
 * go.mongodb.org/mongo-driver/bson
 * go.mongodb.org/mongo-driver/mongo
 * go.mongodb.org/mongo-driver/mongo/options

# Resources

* Docker and MongoDB: https://www.mongodb.com/resources/products/compatibilities/docker
* Docker official image: https://hub.docker.com/_/mongo
* mongosh documentation: https://www.mongodb.com/docs/mongodb-shell/