This API is deprecated. Please check the new [REST API documentation](https://github.com/nextcloud/notes/blob/master/docs/api/README.md).

## Get all notes

* **Status**: Implemented
* **Method**: GET
* **Route**: /notes
* **Parameters**: 
  * **exclude** (since 0.5): fields which should be excluded, seperated with a comma e.g.: **?exclude=content,title**
* **Returns**:
```js
[
    {
        "id": 76,
        "modified": 1376753464,
        "title": "New note",
        "category": "sub-directory",
        "content": "New note\n and something more",
        "favorite": false
    }, // etc
]
```
Note: the attribute `favorite` exists since 2.1.0. The attribute `category` exists since 2.2.0 and contains the sub-directory in which the note is located (`string` or `null` if none).

## Get a note

* **Status**: Implemented
* **Method**: GET
* **Route**: /notes/{noteId}
* **Parameters**: 
  * **exclude** (since 0.6): fields which should be excluded, seperated with a comma e.g.: **?exclude=content,title**
* **Return codes**:
  * **HTTP 404**: If the note does not exist
* **Returns**:
```js
{
    "id": 76,
    "modified": 1376753464,
    "title": "New note",
    "category": "sub-directory",
    "content": "New note\n and something more",
    "favorite": false
}
```
Note: the attribute `favorite` exists since 2.1.0. The attribute `category` exists since 2.2.0 and contains the sub-directory in which the note is located (`string` or `null` if none).


## Create a note
Creates a new note and returns the note. The title is generated from the first line of the content. If no content is passed, a translated string **New note** will be returned as title

* **Status**: Implemented
* **Method**: POST
* **Route**: /notes
* **Return codes**:
  * **HTTP 507**: If the server storage is full
* **Parameters**: 
```js
{
    "content": "New content",
    "category": "sub-directory",
    "modified": 1376753464,
    "favorite": false
}
```
Note: the attributes `modified` and `favorite` are optional and exist since 2.1.0. If `modified` is omitted, the notes modified date is set to the current server time. The attribute `category` is optional and exists since 2.3.0.

* **Returns**:
```js
{
    "id": 76,
    "modified": 1376753464,
    "title": "New title",
    "category": "sub-directory",
    "content": "New content",
    "favorite": false
}
```
Note: the attribute `favorite` exists since 2.1.0. The attribute `category` exists since 2.2.0 and contains the sub-directory in which the note is located (`string` or `null` if none).

## Update a note
Updates a note with the id noteId. Always update your app with the returned title because the title can be renamed if there are collisions on the server. The title is generated from the first line of the content. If no content is passed, a translated string **New note** will be returned as title

* **Status**: Implemented
* **Method**: PUT
* **Route**: /notes/{noteId}
* **Parameters**: 
```js
{
    "content": "New content",
    "category": "new sub-directory",
    "modified": 1483888647,
    "favorite": true
}
```
Note: the attributes `modified` and `favorite` are optional and exist since 2.1.0. If `modified` is omitted, the notes modified date is set to the current server time. If `favorite` is omitted, the notes favorite attribute is not changed. Since 2.1.0, `content` is optional. If `content` is omitted, the notes content is not changed. The attribute `category` is optional and exists since 2.3.0.

* **Return codes**:
  * **HTTP 404**: If the note does not exist
  * **HTTP 507**: If the server storage is full
* **Returns**: 
```js
{
    "id": 76,
    "modified": 1483888647,
    "title": "New title",
    "category": "new sub-directory",
    "content": "New content",
    "favorite": true
}
```
Note: the attribute `favorite` exists since 2.1.0. The attribute `category` exists since 2.2.0 and contains the sub-directory in which the note is located (`string` or `null` if none).



## Delete a note
Deletes a note with the id noteId

* **Status**: Implemented
* **Method**: DELETE
* **Route**: /notes/{noteId}
* **Parameters**: none
* **Return codes**:
  * **HTTP 404**: If the note does not exist
* **Returns**: nothing