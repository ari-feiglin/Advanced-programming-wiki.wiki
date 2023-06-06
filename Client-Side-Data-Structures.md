On the clientside of things (in the `src/` directory), instead of interacting directly with JSON objects received by the server, the client converts these first to JavaScript objects.
These are defined in the `Data-Structs/data-structs` file.

## `User`
The `User` class represents a user.

### `constructor`

The signature of the `User`'s constructor is
```js
constructor(username, name, avatar, about)
```
where the `username` is the username of the user, `name` is the display name of the user, `avatar` is the profile picture of the user, and `about` is the about me of the user.

### `toJSON`

```js
toJSON()
```
This converts the `User` instance into a JSON object understandable by the server.

### `fromJSON`

```js
static fromJSON(json)
```
This factory method generates a new `User` instance whose fields are determined by the fields in the JSON `json`.

For example:
```js
const user1 = new User(...);
const user2 = User.fromJSON(user1.toJSON());
```
Will create two essentially identical `User` instances.

## `Message`

This object represents a message.

### `constructor`

```js
constructor(sender, text, time, id)
```
`sender` is a `User` instance, the user who sent the message.
`text` is the content of the message, `time` is the time the message was created, and `id` is the ID of the message.

### `toJSON`

```js
toJSON()
```
This converts the `Message` instance into JSON understandable by the server.

### `fromJSON`

```js
static fromJSON(json)
```
Creates a `Message` instance from JSON `json`.

## `LastMessage`

The `LastMessage` is effectively a more barebones `Message` class, as it doesn't store the sender of the message.
The following methods are essentially the same as the methods explained above:

```js
constructor(text, time, id)
toJSON()
fromJSON()
```

As well as the above methods, `LastMessage` also allows you to convert a `Message` to a `LastMessage` via the factory method
```js
static fromMessage(message)
```

## `Chat`

This represents a chat between two users.
