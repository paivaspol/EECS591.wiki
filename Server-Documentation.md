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
* `200 (OK)`, if write succeeded
* `400 (Bad Request)`, if client provided bad request information
* `500 (Internal Server Error)`, if write failed server-side

[TODO]: Describe the logic of the server when it has to replicate the metadata

#### __/read__ `GET`

__input:__

Parameters in query string:
* **filename:** the filename

__output:__

  1. _if file exists locally:_ return the file content with a `200 (OK)`
  2. _if file exists on another server:_ look up where the file is and return the server id to the client
    * **Chris' recommendation**: Have a `302 (Found)` status returned with the other server's URI
  3. _file does not exist:_ `404 (File Not Found)`

#### __/transfer__ `PUT`

__Description:__ Moves the file from the origin to the destination. Then, delete the file from the origin.

__input:__ filename, origin, destination

__output:__ `200 (OK)`, if move succeeded. `404`, if file not found. `500`, if move failed.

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