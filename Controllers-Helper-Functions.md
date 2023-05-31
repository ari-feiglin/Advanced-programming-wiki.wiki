`controllers/contol-utils.js` provides some useful helper functions for the implementation of controllers.

### Generic Request Wrappers

Generic Request Wrappers are simply asynchronous functions which accept a request handler, a response object, and the status to send on completion of the request.
A Generic Request Wrapper simply runs the request handler, and if the handler succeeds and returns a value, it sends that value back to the client.
If the handler fails (throws an error), then that error is sent to the client.
Errors are handled better when they are thrown as a `ServerError`, so in the case of an error in a model, throw a `ServerError` (see the page on models for more information).
If the error is not a `ServerError`, the Generic Request Wrapper assumes the error originated as an internal error and sends a response with status 500.

#### `genericReqWrapper`

This is the backbone of the wrappers, its signature is
```js
function genericReqWrapper(reqHandler, res, success_status)
```
It runs `reqHandler`, if `reqHandler` resolves (does not error) then it sends the result of the `reqHandler` **by JSON** with the status `success_status`.
Otherwise, if `reqHandler` rejects (errors), then if available it sends the error message to the client with the status provided by the error.
The status is available only if the error is of type `ServerError` (discussed in the wiki page on models).
Thus when writing request handlers (which themselves are merely a simple calling wrapper around a model), take care to detect possible errors and convert them to `ServerErrors` in order to have significant error handling.

#### `genericReqSendWrapper`

This has the same signature as `genericReqWrapper:
```js
function genericReqSendWrapper(reqHandler, res, success_status)
```
and functions similarly, the only difference is on success it sends the result **as text** instead of JSON.
This is used by the Tokens route.

#### `genericVerifiedReqWrapper`

Has the signature:
```js
function genericVerifiedReqWrapper(authorization, reqHandler, res, success_status)
```
This simply verifies that the client has the proper authorization (token), and then calls `genericReqWrapper(reqHandler, res, success_status)`.
If the client's authorization is faulty, it sends a message with status 401 in response.

`authorization` should be `req.headers.authorization`, where `req` is the client's request.

***

#### `getUsername`

Has the signature:
```js
function getUsername(req)
```
This gets the username of the client who made the request `req`.
This can only succeed if the client has a working token.
In the case that they don't, this function will throw a `ServerError`.