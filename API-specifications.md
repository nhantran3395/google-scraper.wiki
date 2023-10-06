## Auth endpoints

#### Login

```
POST /login
```

Request:
```
{
    "email": "user_email@example.com",
    "password": "password"
}
```

Response:
```
{
    "ok": true,
    "token": "",
    "email": "user_email@example.com",
    "firstName": "User",
    "lastName": "Hayes"
}
```

#### Register

```
POST /register
```

Request
```
{
    "email": "rayhayes@gmail.com",
    "password": "linda2",
    "firstName": "Ray",
    "lastName": "Hayes"
}
```

Response
```
{
    "ok": true
}
```

## Keywords endpoints

#### Get keywords

```
GET /keywords
```

Response:
```
{
    "ok": true,
    "keywords": [
        {
            "resultCount": 173000000,
            "createdAt": "2023-10-05T15:50:30.642Z",
            "keywordId": "9e00542b-dc84-4698-9e39-b0afb504143c",
            "linkCount": 63,
            "adWordsCount": 0,
            "uploadId": "9c85c02b-5ff4-44de-aad9-40e393dafdfd",
            "body": "macbook pro m2"
        },
        ...
    ]
}
```

#### Get a single keyword

```
GET /keywords/:id
```

Response:
```
{
    "ok": true,
    "keyword": {
        {
            "resultCount": 173000000,
            "createdAt": "2023-10-05T15:50:30.642Z",
            "keywordId": "9e00542b-dc84-4698-9e39-b0afb504143c",
            "linkCount": 63,
            "adWordsCount": 0,
            "uploadId": "9c85c02b-5ff4-44de-aad9-40e393dafdfd",
            "body": "macbook pro m2"
            "rawHtmlResult": <html page>
        },
        ...
    }
}
```

## Uploads endpoints

#### Get uploads

```
GET /uploads
```

```
{
    "ok": true,
    "uploads": [
        {
            "uploadId": "9c85c02b-5ff4-44de-aad9-40e393dafdfd",
            "createdAt": "2023-10-05T15:50:30.642Z",
            "updatedAt": "2023-10-05T15:50:30.642Z",
            "name": "sample.csv",
            "keywordCount": 5,
            "userId": "ae83b2e9-eb71-409e-ac34-82a27e68922a"
        },
        ...
    ]
}
```

#### Upload a new file

```
POST /uploads
```