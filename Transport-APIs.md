This page outlines how to implement the Message Protocol in a given transport mechanism.  This ensures all server and client implementations will be interchangeable given that they talk the same transport.

## Sockets

Raw/Berkeley sockets can be used as an implementation following the given requirements:

* Messages must be `\n` terminated

## WebSockets

WebSockets must follow:

* Must use wss protocol (ws over https)
* Must use the message protocol version (current version is `V0.1`) as the websocket protocol e.g. `webSocket = new WebSocket(url, 'V0.1');`

## REST

The api can be prefixed down any given path (e.g. example.com/chat, example.com/api/chat, example.com/api/com/chat), but the bottom portion of the url must adhere to the following endpoints: