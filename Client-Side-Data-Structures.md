On the clientside of things (in the `src/` directory), instead of interacting directly with JSON objects received by the server, the client converts these first to JavaScript objects.
These are defined in the `Data-Structs/data-structs` file.

# Data Structures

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

```js
constructor(user, id)
```
`user` is the other `User` in the chat, `id` is the ID of the chat.

### `lastTime`

```js
get lastTime()
```
Formats the time of the last message in the chat.

### `prependMessage`

```js
prependMessage(message)
```

Prepends a `Message` message to the chat.
Since the client actually renders the messages in reverse, to add a `Message` to the end of the chat you must use this method.

### `appendMessage`

```js
appendMessage(message)
```

Appends a `Message` to the chat.
In practice this actually adds the `Message` to the beginning of the chat.

### `map`

```js
map(func)
```

Creates an array where the *i*th element is the image of the *i*th `Message` in the chat by `func`.
Ie. returns an array which can be thought of like
```js
[func(chat.messages[0]), func(chat.messages[1]), ... , func(chat.messages[n]), ... ]
```

### `setMessages`

```js
setMessages(messages)
```

Takes an array of messages `messages` and set the `Chat`'s messages to be equivalent to this array.
The order of the array is reversed (ie. every `Message` in `messages` is prepended).

### `setMessagesFromJSON`

```js
setMessagesFromJSON(messages_json)
```

Like `setMessages` but `messages_json` is an array of JSON objects which can be converted to `Messages`.

### `fromJSON`

```js
static fromJSON(json)
```

This factory method converts a JSON `json` to a `Chat`.
Since the chat received by the client from the server can (will) just be the metadata on the chat and not the messages, if `json` does not contain a `messages` field, the `Chat` created will have no messages.

## `PrimaryUser`

This class represents the current logged in user.
It stores the `User`, `Chat`s, and password of the user.

```js
constructor(user, chats, password)
```

`user` is the `User` representing the currently logged on user, `chats` is an array of `Chat` instances, and `password` is the password of the user.

### `setMe`

```js
setMe(user)
```

If `user` is an instance of `PrimaryUser`, this sets the `PrimaryUser` instance to be equivalent to `user`.
This should be used, for example, with `currentUser` which is initialized to be `new PrimaryUser(null, null, null)`.

### `addChat`

```js
addChat(chat)
```

Adds a `Chat` `chat` to the chats of the `PrimaryUser`.

***

# Functions

### `showTime`

```js
showTime(timestamp)
```

Prints the time represented by `timestamp` in the format `H?H:MM D?D/M?M/YYYY`.

### `showRelativeTime`

```js
showRelativeTime(timestamp)
```

Prints the time represented by `timestamp` as relative time:
+ if the difference between `timestamp` is less than a minute, it prints the number of 10s of seconds have past (followed by `sec ago`).
+ if the difference between `timestamp` is less than an hour, it prints the number of minutes have past.
+ if the difference between `timestamp` is less than 24 hours, it prints the number of hours have past.
+ else prints in the format `D?D/M?M/YYYY`.

# Global Variables

### `currentUser`

This is an instance of `PrimaryUser` which corresponds to the user logged in.
It is initialized like so
```js
let currentUser = new PrimaryUser(null, null, null);
```

To initialize it with actual significant values, use `currentUser.setMe`.