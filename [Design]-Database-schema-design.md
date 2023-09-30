The `dbdiagram.io` schema design 

Link: https://dbdiagram.io/d/Scrapper-651796d5ffbf5169f0c55e12

![Scrapper](https://github.com/nhantran3395/scrapper/assets/50472067/4afd6cdb-382b-49f1-bbd2-746f506c23e5)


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
  user_id uuid [ref: > User.user_id]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}
```

