# SQL

#### 1: Implementing Efficient Pagination

source: https://mysql.rjweb.org/doc.php/pagination

Pagination is basically retrieving data in pages (e.g. 10 at a time). The mysql article goes over multiple naive attempts to arrive at the following efficient solution.

```SQL
INDEX(topic, is_deleted, id)

SELECT  *
    FROM  items
    WHERE topic = 'xyz'
      AND id > 876
      AND is_deleted = 0
    ORDER BY id ASC
    LIMIT 11
```

Note

- avoid simply using OFFSET (slow for later pages)
- id is similar to datetime but guaranteed to be unique
- instead of deleting entries, have an is_deleted flag (helps with handling concurrency issues such as delete/insert during pagination)
  - also including it in the index increases efficiency
- when getting 10 pages at a time, instead get 11 so you know you can have a "next page" button
- you can use LIMIT 41 OFFSET 10 to get the next 4 pages in advance