# Python Day 14 Notes: Library System Project and Revision

## 1. Goal

Add books, register members, lend and return. It uses classes, dataclasses, inheritance-free composition and custom exceptions.

**Composition** means one class holds objects of another.

## 2. Complete code (library.py)

```python
from dataclasses import dataclass, field

class LibraryError(Exception):
    pass

@dataclass
class Book:
    isbn: str
    title: str
    borrowed_by: str | None = None

@dataclass
class Member:
    member_id: str
    name: str
    books: list = field(default_factory=list)

class Library:
    def __init__(self):
        self.books = {}
        self.members = {}

    def add_book(self, book):
        self.books[book.isbn] = book

    def add_member(self, member):
        self.members[member.member_id] = member

    def _find(self, member_id, isbn):
        if member_id not in self.members or isbn not in self.books:
            raise LibraryError("Unknown member or book")
        return self.members[member_id], self.books[isbn]

    def lend(self, member_id, isbn):
        member, book = self._find(member_id, isbn)
        if book.borrowed_by:
            raise LibraryError("Already borrowed")
        book.borrowed_by = member_id
        member.books.append(isbn)

    def give_back(self, member_id, isbn):
        member, book = self._find(member_id, isbn)
        if book.borrowed_by != member_id:
            raise LibraryError("Not borrowed by this member")
        book.borrowed_by = None
        member.books.remove(isbn)

    def available(self):
        return [b.title for b in self.books.values() if not b.borrowed_by]

lib = Library()
lib.add_book(Book("1", "Python Basics"))
lib.add_book(Book("2", "Clean Code"))
lib.add_member(Member("m1", "Suresh"))
lib.lend("m1", "1")
print(lib.available())    # ['Clean Code']
try:
    lib.lend("m1", "1")
except LibraryError as e:
    print(e)              # Already borrowed
lib.give_back("m1", "1")
print(lib.available())    # ['Python Basics', 'Clean Code']
```

## 3. Revision checklist (Days 1-13)

- [ ] Types, conditions, loops, functions
- [ ] Strings, lists, tuples, sets, dicts
- [ ] Comprehensions, lambda, recursion
- [ ] Files, CSV, JSON, exceptions
- [ ] Modules, venv, Git
- [ ] Classes, inheritance, dunder methods, dataclasses

## 4. Practice

- [ ] Save the library to JSON
- [ ] Limit each member to three books
