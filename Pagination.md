# Table of Contents

- [General](#general)
- [Pagination](#pagination)
- [Example](#example)
- [Default & Maximum](#default--maximum)

***

# General

In some cases, requests results in a very large amount of returned resources (e.g. orders, products, ...). To ensure quick result times and small network load, interfaces may return a list with resources and a way to navigate these lists.

💡 Please pay attention to the response pattern to identify how to handle lists.

There are two common ways list handling is implemented. One way is to retrieve the next entry of a list by using links for navigation the entries. The other is by provding list pages to iterate through lists.

# Pagination

For pagination, the basic query parameter `pageSize`(e.g. `?pageSize=10`) can be used to define the maximum amount of resulting entities returned per request. **The interface itself can reduce the limit lower than you query parameter limit.**

# Example

```json
"pagination": {
   "pageSize": 10,
   "pageIndex": 7,
   "totalPages": 22,
   "totalItems": 212,
   "self": "&pageSize=10&pageIndex=7",
   "first": "&pageSize=10&pageIndex=1",
   "prev": "&pageSize=10&pageIndex=6",
   "next": "&pageSize=10&pageIndex=8",
   "last": "&pageSize=10&pageIndex=22"
}
```

# Default & Maximum

You will find Qilin.Cloud default `pageSize` on this wiki page: [Timeouts & Defaults](https://github.com/QilinCloud/QilinCloud/wiki/Timeouts-&-Defaults)

The maximum allowed value for `pageSize` is 500.