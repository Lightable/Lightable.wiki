## Self-hosting (SERVER ONLY)

### Getting started

#### Prerequisites 

**At this time is docker is required to run lightable's services**

1. Have Docker installed
2. Have Docker Compose installed (for ease-of-use)

#### What services will be run

1. ScyllaDB (Message DB)
2. MongoDB (User DB, general purpose)
3. GraalVM (Underlying JVM for lightable's services)
4. Python (Nudity Detection API)
5. TensorFlow (Use in nudity detection API)

#### Storage & Memory requirements

A single server instance of lightable will use around 250-500mb (With 50, concurrently connected clients)

ScyllaDB by default takes the entire system memory. This is not good for hosting it on the same system as the other services. You can set this using ENV flags

MongoDB memory is proportional to the data on the DB

TensorFlow will spike around 2-5gb of memory when doing detection (it will also eat all the CPU, this is no [exaggeration](https://raw.githubusercontent.com/brys0/Lightable/pre-alpha/assets/WindowsTerminal_fkoirxkfqO.png)). It will spin back down and free up resources once its finished. 


#### [Docker Compose](https://github.com/brys0/Lightable/blob/pre-alpha/.docker/docker-compose.yml)



 

