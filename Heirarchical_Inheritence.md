# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
```
class Details:
    def get_details(self):
        self.name = input("Enter name: ")
        self.age = input("Enter age: ")

    def show_details(self):
        print("Name:", self.name)
        print("Age:", self.age)


class Employee(Details):
    def get_employee(self):
        self.get_details()
        self.emp_id = input("Enter employee ID: ")
        self.salary = input("Enter salary: ")

    def show_employee(self):
        self.show_details()
        print("Employee ID:", self.emp_id)
        print("Salary:", self.salary)


class Patient(Details):
    def get_patient(self):
        self.get_details()
        self.disease = input("Enter disease: ")
        self.room_no = input("Enter room number: ")

    def show_patient(self):
        self.show_details()
        print("Disease:", self.disease)
        print("Room Number:", self.room_no)


print("Enter Employee Details")
e = Employee()
e.get_employee()

print("\nEnter Patient Details")
p = Patient()
p.get_patient()

print("\nEmployee Information")
e.show_employee()

print("\nPatient Information")
p.show_patient()
```
## Sample Output
<img width="950" height="742" alt="image" src="https://github.com/user-attachments/assets/a43c4f84-afbd-435d-90f4-da9c07cdea0c" />

