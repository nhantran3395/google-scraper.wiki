## Auth endpoints
#### Login
```
POST /login
```
#### Sign-up
```
POST /register
```
## Keyword endpoints
#### Upload CSV with search keywords
```
POST /keywords
```
#### Get keywords
```
GET /keywords
```
#### Get a single keyword
```
GET /keywords/:id
```
## Scrape endpoints
#### Trigger a scrape run (API Server -> Serverless function)
```
POST /scrapes
```

Request:
```
{
  keywords: ["string"]
}
```
#### Report the status of a run (Serverless function -> API Server)
```
PUT /scrapes/:name
```

Response:
```
{
  ok: "true",
  status: "finished" | "errored"
  data: 
}
```