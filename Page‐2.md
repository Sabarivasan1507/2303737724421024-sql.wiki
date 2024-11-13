3.Distinct and order by 

select distinct Salary from Employee;

![Screenshot (158)](https://github.com/user-attachments/assets/00078814-9074-4420-9dae-c2c02fe9e269)


select * from Employee
order by Name,Salary desc;

![Screenshot (159)](https://github.com/user-attachments/assets/8a534f32-7545-4de0-af42-4ffdfaa1fbe2)

select * from Employee  
order by (case Address 
when 'Chennai' then 1
when 'Erode' then 2
when 'Vellakovil' then 3 
when 'Dharapuram' then 4
when 'Thanjavur' then 5 
when 'Perundurai' then 6
else 100 end),Name;

![Screenshot (160)](https://github.com/user-attachments/assets/db76f67e-0040-469b-b16f-f49e77ee75e5)


4.Aggregate Functions 

select count(*) from Employee;

![Screenshot (161)](https://github.com/user-attachments/assets/15948a57-e69d-4276-8903-b4eae882541f)

select avg(Salary)from Employee
where HireDate>'2021-01-01';

![Screenshot (162)](https://github.com/user-attachments/assets/a4eb2931-8aa9-4499-bd62-c4bbde23fd15)

select max(Salary) Maximum_Salary from Employee;

![Screenshot (163)](https://github.com/user-attachments/assets/8bb8b0f8-0df3-491d-aaaa-7e784dce8ce9)

5.String and date functions

select UCASE (Name) Name_in_Caps,HireDate from employee;

![Screenshot (164)](https://github.com/user-attachments/assets/f914278f-d473-4717-bed7-0b4808202183)

select Address,Left(Name,4) First_4letters from Employee;

![Screenshot (165)](https://github.com/user-attachments/assets/ec4a7530-d48d-403c-8ad0-d8bfb9cde3cd)

select now();

![Screenshot (166)](https://github.com/user-attachments/assets/bbd71d3e-a4c2-4b10-a029-c41f91449d92)

select date_add(curdate(),Interval 1 month)Date_after_one_month;

![Screenshot (167)](https://github.com/user-attachments/assets/6d1513c9-e5f0-4e1e-8d52-5bcf78aab688)

select datediff('2024-02-09','2020-08-18');

![Screenshot (169)](https://github.com/user-attachments/assets/3ce25062-3bca-49fc-9056-3c007346e939)

6.Group by and having

select Address ,avg(Salary) Avg_Salary from employee
group by Address;

![Screenshot (170)](https://github.com/user-attachments/assets/d4ba88a7-b697-46ef-ba64-6afa0ff86e52)

select Address,count(EmployeeId)Total_no_of_employees
from Employee group by Address
having count(EmployeeId)>1;

![Screenshot (171)](https://github.com/user-attachments/assets/66d38b0d-06a2-43c7-9b6c-f9cac5d66edf)

7.Adding constraints
     Default,Not Null and check

alter table Employee alter Salary set default 250000.00;
alter table Employee modify Address varchar(255) not null;
alter table Employee add constraint Check_salary CHECK (Salary>10000.00);

![Screenshot (173)](https://github.com/user-attachments/assets/f58391a9-b27f-44b2-9306-34f4a5ff7652)

8.Adding foreign key 

CREATE TABLE Departments (
    Department_id INT PRIMARY KEY AUTO_INCREMENT,
    Department_name VARCHAR(50) NOT NULL,
    Employee_id INT
)AUTO_INCREMENT = 101;

ALTER TABLE Departments
ADD CONSTRAINT fk_employeeid
FOREIGN KEY (Employee_id) REFERENCES Employee(EmployeeID);

![Screenshot (174)](https://github.com/user-attachments/assets/6bf1d714-5168-4393-90fa-8ff20a3d486c)

