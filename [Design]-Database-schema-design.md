The `dbdiagram.io` schema design 

Link: https://dbdiagram.io/d/Scrapper-651796d5ffbf5169f0c55e12

![Scrapper](https://github.com/nhantran3395/scrapper/assets/50472067/e281ce7c-77f5-4fc0-9762-69e05672e7f7)

```
Table User {
  user_id uuid [primary key]
  email unique [not null]
  password varchar [not null]
  first_name varchar [not null]
  last_name varchar [not null]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}

Table Keyword {
  keyword_id uuid [primary key]
  adwords_count number [not null]
  result_count number [not null]
  search_time decimal [not null]
  link_count number [not null]
  result blob [not null]
  body varchar [not null, note: "the keyword's content"]
  user_id uuid [ref: > User.user_id]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}
```

