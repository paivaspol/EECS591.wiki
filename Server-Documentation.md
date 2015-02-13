# Server

This is the design document for the `Server`. The main responsibility of the server is that it accepts and serves files from and to the client. The system is like a distributed file storage that spans multiple nodes. The server consists of three components:

1. REST Interface
2. Logger
3. Metadata

## REST Interface

The REST Interface contains the following endpoints:

#### __/write__ `PUT`

__input:__

A `multipart/form-data` request consisting of:
* **filename:** the filename
* **file:** the file encoded in the request body

__output:__
* `200 (OK)`: if write succeeded
* `400 (Bad Request)`: if client provided bad request information
* `500 (Internal Server Error)`: if write failed server-side

[TODO]: Describe the logic of the server when it has to replicate the metadata

#### __/read__ `GET`

__input:__

Parameters in query string:
* **filename:** the filename

__output:__

* `200 (OK)`: file exists locally, return the file content
* `302 (Found)`: file is on another server, look up where the file is and return the server id to the client
    * **Chris' recommendation**: Have a `Location` header returned with the other server's URI
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: file not found in system
* `500 (Internal Server Error)`, if write failed server-side

#### __/transfer__ `PUT`

__Description:__

Moves the file from the origin to the destination. When transfer is complete, delete the file from the origin.

__input:__
* **filename:** the filename
* **origin:** the URI of the origin server
* **destination:** the URI of the destination server

__output:__
* `200 (OK)`: if transfer succeeded
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: if file not found
* `500 (Internal Server Error)`: if move failed

#### __/replicate__ `PUT`

__Description:__ Replicates the file from the origin to the destination

__input:__ filename, origin, destination

__output:__ `200 (OK)`, if replication succeeded. `404`, if file not found. `500`, if replication failed.

#### __/retrieveLogs__ `GET`

__input:__ none

__output:__ all the logs on the server

## Logger

The logger should be called every time a file is accessed. The log can be used to infer the number of access to each file by a separate aggregator.

### Log Description

__Log Schema:__

## Metadata

Contains the following information:

1. Server Identifier
2. Locations of files