# Protocol description

## Identification-only shared message history
* Central data structure is a timestamped history of key-signed messages from users
* Messages can be fairly arbitrary data, but idea is text-like with markup
* Users aren’t authenticated, but they are identified by their public key (plus short name for readability), and all messages must be signed
* Clients can request history of messages and list of public keys (so anyone can stand up a server of their own without losing chat history
* Servers have their own key-pairs, and can be configured to trust other server’s keys and forward messages from clients
* Signatures are always of the JSON data excluding the signature item. No unnecessary whitespace or headers/footers/encapsulation.
* Need to look into encoding media as part of messages (it CAN be done! Data URI scheme)


## Protocol notes
* Client Timestamps are not trusted, used as nonces. 
* Signatures are always **of the entire JSON message** object excluding signature (order matters).
* I’ve been using `\n` to indicate end of message, but might need to re-think this. Primarily because it makes java’s `BufferedReader.readLine()` block for a complete message without knowing max message length. Either we use a terminator character, or re-work the message history message and get a maximum length.

## Sequence of operations

Typical sequence of operations:
(not shown: server verifies all signatures on messages, responds with “rejected” with reason “signature” for any non-verified message)
1. Server starts, reads/loads history and key-nick associations, begins accepting connections
2. Client starts, loads keys (if they exist) or generates keys (if they don’t)
3. Client initiates connection to server, sends “hello”
4. Server records key-nick association
5. Client subscribes to receive (subset of?) messages
6. Server adds client to list of clients that are listening
7. Clients send messages to server which relays them to listening clients
8. Client disconnects with “disconnect,” server removes from listening list and closes connection

## Message format

General message format:
```
{ message: <message_data>, sig: <Base64> }
```

`message_data` format:
```
{ 
  type: <type>,
  nick: <str>,
  time: <timestamp>,
  content: <object>
}
```

## Thoughts about the protocol

### Desired properties
* Should be encrypted, as long as we can do that easily
* Users are identified by public key
* The server shouldn't "own" the data

### Consequences of current protocol (possibly NOT desired)
* Protocol is streaming (not RESTful)
* Server is a single topic/group