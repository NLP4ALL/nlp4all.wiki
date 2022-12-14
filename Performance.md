Major performance issue should be addressed as they come up, but profiling will reveal where the most time is being spent.

Some resources to keep in mind especially for Models with large amounts of data in columns, or joins upon joins are

- lazy loading; and
- selective querying (i.e., not all columns only a subset)

https://docs.sqlalchemy.org/en/20/orm/queryguide/relationships.html#lazy-loading

https://docs.sqlalchemy.org/en/20/orm/queryguide/columns.html