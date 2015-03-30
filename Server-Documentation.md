# Server

This is the design document for the `Server`. The main responsibility of the server is that it accepts and serves files from and to the client. The system is like a distributed file storage that spans multiple nodes. The server consists of three components:

1. REST Interface
2. Logger
3. Metadata

## REST Interface

The REST Interface contains the following endpoints:

#### __/write__ `POST`

__input:__

A `multipart/form-data` request consisting of:
* **filename:** the filename
* **file:** the file encoded in the request body
* *ip:* the requester's IP (for simulation's sake) - default to actual client IP if not specified

__output:__
* `201 (Created)`: if write succeeded, also return in JSON format the UUID of the file
* `400 (Bad Request)`: if client provided bad request information
* `500 (Internal Server Error)`: if write failed server-side

[TODO]: Describe the logic of the server when it has to replicate the metadata

#### __/read__ `GET`

__input:__

Parameters in query string:
* **uuid:** the UUID of the file
* *ip:* the requester's IP (for simulation's sake) - default to actual client IP if not specified
* *delay:* an optional parameter that the user can specify to have the server delay for the amount of time, in seconds, passed in.
* *source_uuid:* an optional parameter to denote that this is a request from another data item - describes data interdependencies

__output:__

* `200 (OK)`: file exists locally, return the file content
* `302 (Found)`: file is on another server, look up where the file is and return the other server's URI to the client in the response.
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: file not found in system
* `500 (Internal Server Error)`, if write failed server-side

#### __/transfer__ `PUT`

__Description:__

Moves the file from the origin to the destination. When transfer is complete, delete the file from the origin. Internally, the servers will use the REST interface to transfer files (e.g. the origin server will call a `PUT` request to `/write` on the destination server).

__input:__

The following parameters are placed in the `body` of the request:
* **uuid:** the UUID of the file
* **destination:** the URI of the destination server
* *ip:* the requester's IP (for simulation's sake) - default to actual client IP if not specified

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
* **destination:** the URI of the destination server
* *ip:* the requester's IP (for simulation's sake) - default to actual client IP if not specified

__output:__
* `200 (OK)`: if replication succeeded
* `400 (Bad Request)`, if client provided bad request information
* `404 (File Not Found)`: if file not found
* `500 (Internal Server Error)`: if replication failed server-side

#### __/file_exists__ `GET`

__Description:__

Returns whether the file is on the machine or not.

__input:__
* **UUID:** the UUID of the file

__output:__
* `200 (OK)`: File is on the server
* `404 (File Not Found)`: File is not on the server

#### __/logs__ `GET`

__Description:__

Retrieves the log for a specific day's worth of requests on the server. Log files are stored as plaintext files in the `/log` folder of the server, with filenames formatted `YYYY-MM-DD` in UTC.

__input:__

Parameters in query string:
* *date:* YYYY-MM-DD (e.g. '2015-02-14') in UTC, if unspecified, will return earliest log
* *ip:* the requester's IP (for simulation's sake) - default to actual client IP if not specified

__output:__
* `200 (OK)`: response with log file for specified date
* `500 (Internal Server Error)`: unknown server errors

#### __/can_move_file__ `GET`

__Description:__

Returns the storage space left on the server. 

__input:__

Parameters in query string:
* N/A

__output:__
* `200 (OK)`: respond with the storage space on the server
* `413 (Request Entity Too Large)`: respond with the storage space on the server

## Logger

Servers will append to a local log file in the `/log` folder every time a request is received. The log can be used to infer:
  1. the number of requests for each file
  2. the amount of migration/replication requests made

A log entry consists of **tab-separated values** with the following components:

  1. `timestamp`
    * *format:* integer (seconds in Unix timestamp)
    * *description:* timestamp of the request
  2. `uuid`
    * *format:* string, or `null` for failed `/write` requests
    * *description:* name of the file that the request is referring to
  3. `source_entity`
    * *format:* string
    * *description:* URI of the entity (e.g. either the server or a client) making the request
  4. `source_uuid`
    * *format:* string
    * *description:* UUID of a data item that is making the request, if any
  5. `destination_entity`
    * *format:* string
    * *description:* URI (e.g. IP address) of the server that the request is made to
  6. `request_type`
    * *format:* string (`write`, `read`, `transfer`, `replicate`)
    * *description:* type of request
  7. `status`
    * *format:* integer (200, 400, 404, 500, etc.)
    * *description:* the return status of the request
  8. `response_size`
    * *format:* integer (in bytes)
    * *description:* total response payload size

## Metadata

Metadata that is shared across servers keeps track of various data for the filesystem necessary to access files. Metadata entries for each file will take the form:

### Files Stored

1. `uuid`
    * *format:* string
    * *description:* the UUID of the file
2. `filename`
    * *format:* string
    * *description:* the original filename of the file
3. `servers`
    * *format:* string (comma-separated list)
    * *description:* a comma-separated list of the URIs of the servers that have the file

### Server Information

1. `URI`
    * *format:* string
    * *description:* the URI of the server