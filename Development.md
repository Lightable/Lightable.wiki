# Development

### Prerequisites 

#### For the server:

1. Have **Java 17 =<** installed
2. Have **ScyllaDB** instance
3. Have **MongoDB** instance
4. Have **Nudity Detection** instance
##### Project Structure 

`/src/main/kotlin/rebase/` (Contains all server files)

* `/controllers` Contains all path controllers for user, analytics, CDN (TBM), etc...
* `/cache` Contains classes for caching messages and users to speed up the API
* `/generator` Contains experimental image generation for lightable
* `/messages` Contains the testing, connector, and Dao's for messages
* `/detection` Contains the implementation for the nudity detection api
* `/schema` Contains MongoDB schema's
* `/interfaces` Contains interfaces to implement in bucket storage or cache storage
* `/compression` Contains compression for the WS connection (zlib) 
* `/Server.kt` Contains the Server and main function. It's quite a mess, apologies. 
* `/FileController.kt` Contains File logic & storage **TBM**
* `/RebaseMongoDatabase.kt` Contains the rebase of the original Mongo database controller. __

Feel free to un-f*ck the project structure whenever you want...

#### For the clients:

1. Have NodeJS installed (It may work with Deno)
2. Have package manager of your choice installed (pnpm is used, so I recommend that)
3. Have GO installed (for desktop-wails)
4. Have Rust installed (for desktop-tauri)

**NOTE** The desktop variants of the client take an **extreme** amount of disk space. Upwards of 10GB!

Installation guide: 

(FOR NODE)
1. `pnpm i`
2. `pnpm update`

**NOTE** You may also need node-gyp/c++ build tools (for sass). This is not only recommended but required for Tauri.

(FOR WAILS)
[See here](https://wails.io/docs/gettingstarted/installation/)



