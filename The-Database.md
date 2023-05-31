The database contains 4 collections:

+ The **Users** collection contains all the information on each user.
A document in the User collection has the following fields:
    + `id`: The id (different from the `_id` inserted by default by mongodb to each document) of the user.
    This should be an integer.
    + `username`
    + `password`
    + `displayName`
    + `profilePic`

+ The **Chats** collection contains metadata on each chat.
A document in the Chats collection has the following fields:
    + `id`: The id of the chat.
    + `users`: An array of all the users in the chat.
    The user objects in this array should be "Displayable Users", meaning they should include only the information necessary for displaying a user: the username, displayName, and profilePic of the user.
    + `lastMessage`: The id of the last message sent in the chat.

+ The **Messages** collection contains all the messages sent.
A document in the Messages collection has the following fields:
    + `chat_id`: The id of the chat that this message belongs to.
    + `id`: The id of the message.
    + `created`: The time of creation for this message (the format for this is given in the API provided to us).
    + `sender`: The user who sent the message (this should be a Displayable User).
    + `content`: The content of the message.