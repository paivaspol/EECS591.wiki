# Server

This is the design document for the `Server`. The main responsibility of the server is that it accepts and serves files from and to the client. The system is like a distributed file storage that spans multiple nodes. The server consists of two components:

1. REST Interface
2. Logger
3. Metadata

## REST Interface

The REST Interface contains the following endpoints:

#### __/write__ `PUT`

__input:__ the file submitted with `multipart/form-data` header

__output:__ response whether the file has been written on the server or not
[TODO]: Describe the logic of the server when it has to replicate the metadata

#### __/read__ `GET`

__input:__ filename

__output:__

  1. _if file exists locally:_ return the file content
  2. _if file exists on another server:_ look up where the file is and return the server id to the client
  3. _file does not exist:_ 404 File Not Found

#### __/retrieveLogs__ `GET`

__input:__ none

__output:__ all the logs on the server

## Logger

## Metadata