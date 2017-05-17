In this section you will learn how to configure a working Gamemate API Environment

## Explanation of the Architecture
The Architecture of the system is composed by 3 layers:
1. Logical Layer (A linux PC or a cluster of linux servers)
2. Cache Layer (Redis cluster)
3. Archives Layer (MariaDB cluster)

Each component is configured on his own and the environment is fully setup when all of them are correctly configured. 

## Prerequisites (Linux)

1. Having Go 1.8 installed in your logical layer
2. Having a Redis cluster running
3. Having a MariaDB cluster running

## Configuring the Cache layer
If your cluster hosts multiple Databases you need to reserve 2 Databases for Gamemate to work properly.

They will be called `RedisDB1` and `RedisDB2`

## Configuring the Archive Layer
You need to import the mysqldump you will find in the repository into your MariaDB cluster. Be sure no error is thrown during the process.

## Configuring the Logical Layer
This is a bit long procedure so prepare yourself:
1. Get the dependencies needed by the logical layer (echo, jwt, crypto, acme, and so on).
2. Move the repository into a folder inside $GOPATH.
3. Change config variables inside configuration folder files to point to your layers in the architecture (setup before).
4. Build the repository source code by running `go build main.go >> logfile`.
5. Move the executable to your logical server/s.
6. Later you will read the logs into the logfile which is created. (if you did not redirect output it will be shown on CLI.
