In `models/database.js` you can import two objects: `database` and `getID`.

#### `database`

This is simply the database that the server uses to store all of its information.

#### `getID`

The signature of this function is
```js
async function getID(collection)
```
and it returns the next ID to use in the collection `collection`.
This allows you to create sequential IDs for each collection.

**Note:** only call getID **immediately before** adding data to the database (if possible), as it will increment the ID counter of the collection, and if some call fails between the `getID` call and the collection's database update, you will have lost that ID.
This isn't really a super big deal, but it would just be weird to have objects with IDs 5 and 7, but not 6 for example.

***

`models/utils.js` has some useful utilities for dealing with models.

#### `ServerError`

This object inherits from `Error`, and is used to communicate a failure in a model.
Its constructor accepts two arguments: a `message` and a `status`.
These are sent as the `message` and `status` in the request back to the client by Generic Request Wrappers (see Controllers Helper Functions) respectively.

So for example, in the model for creating a token, if the username and password don't exist as a pair in the User collection, then the model throws an error like
```js
throw new ServerError("Invalid username or password", 401);
```