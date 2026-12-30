# Python Day 82 Notes: REST API Design

URLs name **things** (nouns); HTTP methods give the action.
```text
GET    /users          list
POST   /users          create (201)
GET    /users/5        read one
PATCH  /users/5        change part
DELETE /users/5        delete (204)
GET    /users?page=2   paginate
```
Avoid `/getUsers`. `GET` must not change data, and errors should share one format.
**Practice:** design URLs for a library.
