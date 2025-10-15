# Books Table – SQL Project
This project contains an SQL script to create a `Books` table with the following structure:

| Column Name      | Data Type          | Description                                         |
|------------------|--------------------|-----------------------------------------------------|
| id               | SERIAL PRIMARY KEY | Unique identifier for each book                     |
| book_title       | varchar(100)       | Book title                                          |
| author_name      | varchar(60)        | Author's name                                       |
| publication_year | INT                | Year of publication                                 |
| number_of_pages  | INT                | Number of pages                                     |
| book_genre       | varchar(50)        | Genre of the book                                   |
| book_price       | NUMERIC(8, 2)      | Price of the book (with decimals)                   |
| date_added       | TIMESTAMP          | Date and time when added (default current timestamp)|

## SQL Code

```sql
CREATE TABLE Books (
    id SERIAL PRIMARY KEY,
    book_title varchar(100),
    author_name varchar(60),
    publication_year INT,
    number_of_pages INT,
    book_genre varchar(50),
    book_price NUMERIC(8, 2),
    date_added TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
##  Usage

1. Open your SQL editor (e.g. **pgAdmin**, **DBeaver**, or **psql**) 
2. Connect to your database  
3. Run the attached script `books_table.sql` 
4. Now you can add, edit, or delete records in the Books table
```




