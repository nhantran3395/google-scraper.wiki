The schema diagram:

Link: https://dbdiagram.io/d/Scrapper-651796d5ffbf5169f0c55e12

![Scrapper (1)](https://github.com/nhantran3395/scrapper/assets/50472067/0d78c14e-513d-4773-8dc9-cfbd4cd350c2)

```
Table Users {
  user_id uuid [primary key]
  email unique [not null]
  password varchar [not null]
  first_name varchar [not null]
  last_name varchar [not null]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}

Table Keywords {
  keyword_id uuid [primary key]
  ad_words_count number [not null]
  result_count number [not null]
  link_count number [not null]
  raw_html_result blob [not null, note: "the raw HTML"]
  body varchar [not null, note: "the keyword's content"]
  upload_id uuid [ref: > Uploads.upload_id]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}

Table Uploads {
  upload_id uuid [primary key]
  keyword_count number [not null]
  name varchar [unique, not null, note: "scrape name"]
  user_id uuid [ref: > Users.user_id]
  created_at timestamp [default: `now()`]
  updated_at timestamp
}
```

