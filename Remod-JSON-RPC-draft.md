Remod implementation based on JSON-RPC 1.0 version. Network part implemented in plain sockets and because of that there no support of https protocol.

* Remod server can listen incoming JSON connection
* Remod server can establish outcoming JSON connections
* Remote clients can subscribe to remod events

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

###Authentication
At first remote client should authorize, if in config not single `jsonauth` that mean remod JSON act in anonymous mode and accept any connections.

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
Server: Remod
Content-Type: application/json-rpc
Content-Length: ...

{
    "result": 1,
    "error": null,
    "id": 0
}
```

If name and password not match then server return authorization failure

```json
HTTP/1.1 503 OK
Server: Remod
Content-Type: application/json-rpc
Content-Length: ...

{
    "result": null,
    "error": "Authentication failure",
    "id": 0
}
```

###Simple communication
After successful authentication remod can recive commands and execute it as cubescript.

Next example show how to get list of all client numbers on server.

Client request
```json
{
    "method": "listclients",
    "params": [],
    "id": 1
}
```

Server answer
```json
{
    "result": "1 2 3 5 7 13",
    "error": null,
    "id": 1
}
```

Next example show how to create custom function which return data.

At start in any .cfg file create following cubescript function
```
jsonrpc_test_params = [
    ret = (format "RPC test: arg1=%1, arg2=%2" $arg1 $arg2)
    result $ret
]
```

After that our server able to execute that code and return result string. On local machine we can execute that code with follow line `test = (jsonrpc_test_params "a1" "a2")` and get in `$test` variable value `RPC test: arg1=a1, arg2=a2`. The code before is equivalent next JSON-RPC request
```json
{
    "method": "jsonrpc_test_params",
    "params": [
        "a1",
        "a2"
    ],
    "id": 2
}
```

Server anser
```json
{
    "result": "RPC test: arg1=a1, arg2=a2",
    "error": null,
    "id": 2
}
```

###Outcoming JSON connections
For work with other server or web application at first you need establish connection and authenticate


###subscribe to events