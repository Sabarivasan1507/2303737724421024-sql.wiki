1.CREATE TABLE Employee (
    EmployeeID INT PRIMARY KEY AUTO_INCREMENT,  
    Name VARCHAR(50) NOT NULL,              
    Salary DECIMAL(10, 2),                       
    Email VARCHAR(100) UNIQUE,                   
    Phone VARCHAR(15),                         
    Address VARCHAR(255));    

alter table Employee drop Email;

ALTER TABLE Employee add HireDate date;


![Screenshot (150)](https://github.com/user-attachments/assets/f729fe8d-eaf7-4d70-85a8-3d011a6d44e3)

2.Insert and select

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Pooja',55000.00,'2023-06-15','5382946321', 'Erode');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Mathi',80000.00,'2020-05-26','6534271836', 'Dharapuram');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Prithi',95000.00,'2020-11-26','7365271836', 'Molasi');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Durga',35000.00,'2025-06-26','9345650297', 'Perundurai');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Swetha',58000.00,'2023-08-16','9095970111', 'Vellakovil');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Nandhu',58000.00,'2023-07-12','7010252895', 'Erode');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Priya',75000.00,'2022-03-16','7653289763', 'Dharapuram');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Kaviya',45000.00,'2022-08-16','7028763946', 'Chennai');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Moni',75000.00,'2024-02-04','94429670111', 'Molasi');

INSERT INTO Employee(Name, Salary, HireDate, Phone, Address) 
VALUES ('Priyan',58000.00,'2023-08-12','8765498735', 'Thanjavur');

SELECT * FROM Employee;

![Screenshot (151)](https://github.com/user-attachments/assets/1a2e3056-b13a-4e95-acc9-50fa9b76b39a)

SELECT Phone,Address FROM Employee;

![Screenshot (152)](https://github.com/user-attachments/assets/67a52530-699a-412b-91a0-a0f5ee655e04)

SELECT * FROM Employee
LIMIT 5;

![Screenshot (153)](https://github.com/user-attachments/assets/5efe8e4c-5b95-46f0-8e0a-d2dc115f2b20)

SELECT * FROM Employee
where Name LIKE '%i';

![Screenshot (154)](https://github.com/user-attachments/assets/f0f416c5-d6be-4e69-a98c-b3571e4bc42e)

SELECT * FROM Employee
where Name LIKE 'P%';

![Screenshot (155)](https://github.com/user-attachments/assets/c79bd76c-596b-4563-b522-298e0169e940)

SELECT * FROM Employee 
Where Address IN ('Chennai','Dharapuram');

![Screenshot (156)](https://github.com/user-attachments/assets/5bd1f1ad-9eaa-4f4e-9b6a-86b0e8043d3c)

SELECT * FROM Employee 
Where Address NOT IN ('Vellakovil');

![Screenshot (157)](https://github.com/user-attachments/assets/49f6b9a2-491e-4573-a342-1f22ed6df1d6)
