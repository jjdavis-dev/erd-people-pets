# People that Own Pets - ERD

## 1. How are entities defined and represented in an ERD?
Entities are real-world objects that we store data about. In an ERD, entities are represented as tables or rectangles.

## 2. How are attributes defined and associated with entities?
Attributes are details that describe an entity. In an ERD, they are listed inside the entity table as columns.

## 3. What is a relationship in an ERD?
A relationship shows how entities connect to each other. In an ERD, relationships are represented with lines between tables and usually use primary keys and foreign keys.

## 4. Types of Cardinality
- One-to-One: One record in a table connects to one record in another table.
- One-to-Many: One record in a table connects to many records in another table.
- Many-to-Many: Many records in one table connect to many records in another table. This usually requires a bridge table.

## 5. People that Own Pets ERD
The ERD includes:
- Person
- Pet
- Ownership

A person can own many pets, and a pet can have more than one owner. Because this is many-to-many, the Ownership bridge table connects Person and Pet.