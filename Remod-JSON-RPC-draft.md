Remod implementation based on JSON-RPC 1.0 version. Network part implemented in plain sockets and because of that there no support of https protocol.

* Remod server can listen incoming JSON connection
* Remod server can establish outcoming JSON connections

##Incoming JSON connection
###Setup
Configuration parameters in `server-init.cfg`
```
jsonport 8082
jsonauth user1 qwerty123
jsonauth user2 abc000
```
`jsonport` TCP port to listen;
`jsonauth` login and password pair for access to server RPC, if in config file no jsonauth command then anonymous connections allowed;

###Simple request log 
1. At first remote client should authorize, if in config not single `jsonauth` that mean remod JSON act in anonymous mode and accept any connections.
```json
POST / HTTP/1.1
Content-Type: application/json-rpc
Content-Length: ...

{
    "method": "authenticate",
    "params": {
        "name": "user1",
        "password": "qwerty123"
    },
    "id": 0
}
```
If name and password match to any `jsonauth` or remod JSON act in anonymous mode then answer is successful
```json
HTTP/1.1 200 OK
Content-Type: application/json-rpc
Content-Length: ...

{
    "result": 1,
    "error": null,
    "id": 0
}
```
If name and password not match then server return authorization failure
HTTP/1.1 503 OK
Content-Type: application/json-rpc
Content-Length: ...

{
    "result": 0,
    "error": "Authorization failure",
    "id": 0
}
```
