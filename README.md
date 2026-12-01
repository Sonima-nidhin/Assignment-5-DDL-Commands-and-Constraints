# Assignment-5-DDL-Commands-and-Constraints
Assignment 5: DDL Commands and Constraints
. Table Creation
create database employee;
use employee;
create table Department(department_id int,department_name varchar(100));
CREATE TABLE location (
    location_id INT PRIMARY KEY,
    location VARCHAR(30));
    CREATE TABLE Employees (
    employee_id INT,
    employee_name VARCHAR(50),
    gender ENUM('M', 'F'),
    age INT,
    hire_date DATE,
    designation VARCHAR(100),
    department_id INT,
    location_id INT,
    salary DECIMAL(10, 2)
);
select*from Department;


Table Alteration


ALTER TABLE Employees
ADD COLUMN email VARCHAR(100) UNIQUE;
select*from employees;
ALTER TABLE Employees
MODIFY COLUMN designation VARCHAR(100);
ALTER TABLE Employees
DROP COLUMN age;
ALTER TABLE Employees
RENAME COLUMN hire_date TO date_of_joining;
select*from employees;

Table Renaming


rename table Department to Departments_info;
rename table location to locations;

  Table Truncation

  
TRUNCATE TABLE Employees;

Database & Table Dropping


DROP TABLE Employees;
DROP DATABASE employee;

Database Recreation:


DROP DATABASE IF EXISTS employee;

Departments Table:

CREATE DATABASE employee;
USE employee;
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE
);


CREATE TABLE Location (
    location_id INT PRIMARY KEY AUTO_INCREMENT,
    location_name VARCHAR(100) NOT NULL UNIQUE
);
  Employees Table:
 
CREATE TABLE Employees (

 
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    gender CHAR(1) CHECK (gender IN ('M', 'F')),
    age INT CHECK (age >= 18),
    hire_date DATE DEFAULT (CURRENT_DATE),
    designation VARCHAR(100),
    department_id INT,
    location_id INT,
    CONSTRAINT fk_emp_department
        FOREIGN KEY (department_id) REFERENCES Departments(department_id),
    CONSTRAINT fk_emp_location
        FOREIGN KEY (location_id) REFERENCES Location(location_id)
);
select*from employees;
