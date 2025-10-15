# Books Table – SQL Project
This project contains an SQL script to create a `Books` table with the following structure:

| Column Name      | Data Type          | Description                                         |
|------------------|--------------------|-----------------------------------------------------|
| id               | SERIAL PRIMARY KEY | Unique identifier for each book                     |
| Book_title       | varchar(100)       | Book title                                          |
| Author_name      | varchar(60)        | Author's name                                       |
| Publication_year | INT                | Year of publication                                 |
| Number_of_pages  | INT                | Number of pages                                     |
| Book_genre       | varchar(50)        | Genre of the book                                   |
| Book_price       | NUMERIC(8, 2)      | Price of the book (with decimals)                   |
| Date_added       | TIMESTAMP          | Date and time when added (default current timestamp)|

## SQL Code

```sql

CREATE TABLE Books (
    id SERIAL PRIMARY KEY,
    Book_title varchar(100),
    Author_name varchar(60),
    Publication_year INT,
    Number_of_pages INT,
    Book_genre varchar(50),
    Book_price NUMERIC(8, 2),
    Date_added TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```


