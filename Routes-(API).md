## Meta Information API
**[GET]** `/_info` : Get overall server information


## Collection API
### Basic CRUD
**[GET]** `/:collection` : Get properties of collection

Response body:
```javascript
{
  /* Name of this collection */
  "name": "name_of_collection"
  /* Number of documents in collection */
  "size": 1
}
```

**[POST]** `/:collection` : Create new collection with specified name

**[DELETE]** `/:collection` : Remove collection with specified name, either all documents in collection

**[PUT]** `/:collection` : Update properties of collection - _Future feature_


## Document API
### Basic CRUD
**[GET]** `/:collection/:key` : Get document with specified key

Response body:
```javascript
{
  /* Key of this document */
  "key": "key_of_document"
  /* Value of this document */
  "value": "contents of document",
  /* Timestamp that means when this document created */
  "created_at": 1487808000000
  /* Timestamp that means when this document expired */
  "expired_at": 1487810000000
}
```

**[POST]** `/:collection/:key` : Create new document with specified key

Request body:
```javascript
{
  /* Value of this document - EMPTY STRING will put when this field is not supplied */
  "value": "put contents of document",
  /* Option that when this document expired in seconds */
  "expire": 10
}
```

Response body:
```javascript
{
  /* Key of this document */
  "key": "key_of_document"
  /* Value of this document */
  "value": "contents of document",
  /* Timestamp that means when this document created */
  "created_at": 1487808000000
  /* Timestamp that means when this document expired */
  "expired_at": 1487810000000
}
```

**[DELETE]** `/:collection/:key` : Remove document with specified key

Request body:
```javascript
{
  /* Option that whether fire expiration callback or not */
  "exp_callback": true
}
```

**[PUT]** `/:collection/:key` : Update document with specified key

Request body:
```javascript
{
  /* Value of this document - EMPTY STRING will put when this field is not supplied */
  "value": "put contents of document",
  /* Option that when this document expired in seconds */
  "expire": 10
}
```

Response body:
```javascript
{
  /* Key of this document */
  "key": "key_of_document"
  /* Value of this document */
  "value": "contents of document",
  /* Timestamp that means when this document created */
  "created_at": 1487808000000
  /* Timestamp that means when this document expired */
  "expired_at": 1487810000000
}
```

### Advance / Scan API
**[GET]** `/:collection/_scan/:key_regex` : Scan documents with key matched with specified regular expression

Response body:
```javascript
{
  "documents": [
    /* Key of this document */
    "key": "key_of_document"
    /* Value of this document */
    "value": "contents of document",
    /* Timestamp that means when this document created */
    "created_at": 1487808000000
    /* Timestamp that means when this document expired */
    "expired_at": 1487810000000
  ]
}
```

**[DELETE]** `/:collection/_scan/:key_regex` : Delete documents with key matched with specified regular expression

**[PUT]** `/:collection/_scan/:key_regex` : Update documents with key matched with specified regular expression

Request body:
```javascript
{
  /* Value of this document - EMPTY STRING will put when this field is not supplied */
  "value": "put contents of document",
  /* Option that when this document expired in seconds */
  "expire": 10
}
```
