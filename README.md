# Library Management Database (MySQL)

A clean relational schema for a Library Management System implemented only with MySQL CREATE TABLE statements, including keys, foreign keys, and constraints.

## ✅ Requirements Covered

- Proper primary keys ( "PRIMARY KEY "), foreign keys ( "FOREIGN KEY "), uniqueness ( "UNIQUE "), not-null columns, and checks ( "CHECK ").
- Relationship types: 1–M and M–N where needed.

## 🧱 Table Overview (brief)

- categories : book subject groupings (unique name).
- publishers : publishing houses (unique name).
- authors : author registry; unique on "(first_name, last_name) ".
- books : core catalog; unique "isbn ", category/publisher FKs, copy counts with safety checks.
- book_authors : junction table for "books " ↔ "authors " (composite PK).
- members : borrowers; unique email, join date default.
- staff : librarians/admins; unique email;.
- loans : borrow records with due/return dates, status, and staff tracking.
- reservations : holds for members; unique per "(book_id, member_id, status) ".
- fines : penalties tied to a member and optionally a loan.

## 👩🏽‍💻 Author

Kyle Okunda — Library Management Database
