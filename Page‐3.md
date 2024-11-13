9.INDEX
**Creating index **
create index INDEXING on Employee(Name);
create index Address on Employee(Address);
show index from Employee;

![Screenshot (175)](https://github.com/user-attachments/assets/74a9e8dd-6e88-4228-a802-779c6d5a7607)

**Delete index**
alter table Employee
drop index INDEXING;
show index from Employee;

![Screenshot (176)](https://github.com/user-attachments/assets/640475fe-323b-4a5e-9e66-23951caf260a)

10.On delete cascade and set null

alter table Employee
add constraint fk_departmentid
foreign key (Department_id) REFERENCES Department(Department_id)
on delete set null;

alter table Employee
add constraint fk_departmentid
foreign key (Department_id) REFERENCES Department(Department_id)
on delete cascade;

![Screenshot (177)](https://github.com/user-attachments/assets/ade90d90-4978-41e5-a716-27b7f23c072c)


11.JOINS

**Inner joins**

SELECT a.author_id,a.author_name,b.title
FROM Authors as a
INNER JOIN Books as b ON a.author_id = b.author_id;

![Screenshot (178)](https://github.com/user-attachments/assets/3055481f-597e-4e0b-908e-b2b3e84f6f75)

**Left joins**

SELECT a.author_id,b.title
FROM Authors as a
LEFT JOIN Books as b ON a.author_id = b.author_id;

![Screenshot (179)](https://github.com/user-attachments/assets/13dd4a07-3cda-4e62-8286-1d31a98dddcc)

**Right joins**

SELECT a.author_id,a.author_name,b.title
FROM Authors as a
RIGHT JOIN Books as b ON a.author_id = b.author_id;

![Screenshot (180)](https://github.com/user-attachments/assets/a3ab221d-1c1f-48c6-88f3-8d72169dea7d)


**Union**

select * from Authors
union all
select * from Books;

