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
* `200 (OK)`: if write succeeded, also return in JSON format the UUID of the file
* `400 (Bad Request)`: if client provided bad request information
* `500 (Internal Server Error)`: if write failed server-side

[TODO]: Describe the logic of the server when it has to replicate the metadata

#### __/read__ `GET`

__input:__

Parameters in query string:
* **uuid:** the UUID of the file

__output:__

* `200 (OK)`: file exists locally, return the file content
* `302 (Found)`: file is on another server, look up where the file is and return the server id to the client
    * **Chris' recommendation**: Have a `Location` header returned with the other server's URI
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: file not found in system
* `500 (Internal Server Error)`, if write failed server-side

#### __/transfer__ `PUT`

__Description:__

Moves the file from the origin to the destination. When transfer is complete, delete the file from the origin. Internally, the servers will use the REST interface to transfer files (e.g. the origin server will call a `PUT` request to `/write` on the destination server).

__input:__

The following parameters are placed in the `body` of the request:
* **uuid:** the UUID of the file
* **origin:** the URI of the origin server
  * **Chris' question:** do we even need the origin? Doesn't the server already know?
* **destination:** the URI of the destination server

__output:__
* `200 (OK)`: if transfer succeeded
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: if file not found
* `500 (Internal Server Error)`: if move failed server-side

#### __/replicate__ `PUT`

__Description:__

Replicates the file from the origin on the destination server. Internally, the servers will use the REST interface to transfer files (e.g. the origin server will call a `PUT` request to `/write` on the destination server).

__input:__

The following parameters are placed in the `body` of the request:
* **UUID:** the UUID of the file
* **origin:** the URI of the origin server
  * **Chris' question:** do we even need the origin? Doesn't the server already know?
* **destination:** the URI of the destination server

__output:__
* `200 (OK)`: if replication succeeded
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: if file not found
* `500 (Internal Server Error)`: if replication failed server-side

#### __/logs__ `GET`

__input:__ none

__output:__
* `200 (OK)`: retrieve all the logs on the server
* `500 (Internal Server Error)`: unknown server errors

## Logger

Both servers and clients will append to a local log every time a request is made. Note that the log will always be kept by the requesting entity, not the responding entity, so as to be able to keep track of latency information. The log can be used to infer:
  1. the number of requests for each file
  2. the amount of migration/replication requests made

A log entry consists of:

  1. `timestamp`
    * *format:* integer (seconds in Unix timestamp)
    * *description:* timestamp of the request
  2. `uuid`
    * *format:* string, or `null` for failed `/write` requests
    * *description:* name of the file that the request is referring to
  3. `source_entity`
    * *format:* string
    * *description:* URI of the entity (e.g. either the server or a client) making the request
  3. `destination_entity`
    * *format:* string
    * *description:* URI (e.g. IP address) of the server that the request is made to
  4. `request_type`
    * *format:* string (`write`, `read`, `transfer`, `replicate`)
    * *description:* type of request
  5. `status`
    * *format:* integer (200, 400, 404, 500, etc.)
    * *description:* the return status of the request
  6. `latency`
    * *format:* integer (in milliseconds)
    * *description:* the time taken to complete the request
  7. `size`
    * *format:* integer (in bytes)
    * *description:* total request payload size
  8. `transaction_id`
    * *format:* string
    * *description:* an ID shared with "related requests" (may be `null`)
    * **not sure if this is needed?**

## Metadata

Metadata that is shared across servers keeps track of various data for the filesystem necessary to access files. Metadata entries for each file will take the form:

1. `uuid`
    * *format:* string
    * *description:* the UUID of the file
2. `filename`
    * *format:* string
    * *description:* the original filename of the file
3. `servers`
    * *format:* string (comma-separated list)
    * *description:* a comma-separated list of the URIs of the servers that have the file