# Locomotor Web API

The Locomotor Web API allows to build applications that interact with *Locomotor* in
others ways than the interfaces we provide out of the box.

## Notice

The Web API consists of HTTP-[RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) endpoints, all of the form `https://server.com/api/ENDPOINT`. Each endpoint represents a service.

All endpoints *must* be called using **HTTPS**. Arguments *must* be sent in **POST**.

The response is a JSON object, which will always
contain a top-level boolean property `success`, indicating *success* or *failure*. 

For *success*, the `data` property will contain the results of the request.

```json
{
  "success": true, // the request has successed
  "data": {
  	// the results object
  } 
}
```

In case of a `failure`, the `message` property will contain a short human-readable error message. The `code` property will contain a code describing the error or what to do with it to the client.

```json
{
  "success": false,
  "message": "An error message",
  "code": n
}
```

In the following code fences describing the API responses, only the ` success` state is shown.

## Token

Except for authentification and registration, **all endpoint require a token**, which identifies the user. 

Our API come with two types of token: **long term** and **short term**.

### Long term token

The long term token is stored by the client. It allows the user to authentificate himself without having to type in a login and a password. It is a 256 characters random string.

### Short term token

The short term token is used to keep track of a client during a session. It has a lifespan of about 2 hours after the last connection. **This is the token require by endpoint.**
