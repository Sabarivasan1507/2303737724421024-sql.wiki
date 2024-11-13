12.Subqueries

SELECT author_id,author_name 
FROM Authors 
WHERE birth_date < '1940-01-01' AND author_id IN (SELECT author_id FROM Book);

![Screenshot (181)](https://github.com/user-attachments/assets/f69df779-e744-4a36-99c4-95ec0f935be5)

SELECT a.author_id,a.author_name, 
(SELECT COUNT(*) FROM Book b WHERE b.author_id = a.author_id) AS book_count
FROM Authors a;

![Screenshot (182)](https://github.com/user-attachments/assets/a57208e1-22cb-48d3-a553-733381613b20)

subqueries using exist

SELECT title 
FROM Books as b
WHERE EXISTS (SELECT 1 FROM Authors as a WHERE a.author_id = b.author_id AND a.birth_date > '1955-01-01');

![Screenshot (183)](https://github.com/user-attachments/assets/36e22b53-3ba2-4548-a588-dad6f31b88b9)

13.ANY

SELECT Name, Salary 
FROM Employee 
WHERE Salary = ANY (SELECT Salary FROM Employee where Salary > 55000.00);

![Screenshot (184)](https://github.com/user-attachments/assets/746432c9-b157-466c-82c5-63115836aa22)

14.VIEWS

CREATE VIEW AuthorBookDetails AS
SELECT a.author_id,a.author_name,b.title,b.publication_year
FROM Authors as a
LEFT JOIN Book as b ON a.author_id = b.author_id;

select * from AuthorBookDetails;

![Screenshot (185)](https://github.com/user-attachments/assets/c662fc01-4db4-4f7a-8e7e-3d364a33c077)




