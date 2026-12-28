# Python Day 40 Notes: PostgreSQL and Deeper SQL

## 1. Ideas
A **foreign key** links tables. An **index** speeds up searches but slows writes. A **transaction** saves all changes or none.
```bash
docker run --name pg -e POSTGRES_PASSWORD=dev -p 5432:5432 -d postgres:17
docker exec -it pg psql -U postgres
```
## 2. SQL
```sql
CREATE TABLE users (id SERIAL PRIMARY KEY, name TEXT NOT NULL);
CREATE TABLE orders (id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id), total NUMERIC(10,2));
CREATE INDEX idx_orders_user ON orders(user_id);
BEGIN;
INSERT INTO users (name) VALUES ('Ravi');
INSERT INTO orders (user_id, total) VALUES (1, 250);
COMMIT;
SELECT u.name, COALESCE(SUM(o.total), 0) FROM users u
LEFT JOIN orders o ON o.user_id = u.id GROUP BY u.id;
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1;
```
## 3. Practice
- [ ] Compare `JOIN` and `LEFT JOIN` for a user with no orders
