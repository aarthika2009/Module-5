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

class Details:

    def __init__(self, name, age):
    
        self.name = name
        
        self.age = age

    def getName(self):
    
        return self.name

    def getAge(self):
    
        return self.age


class Employee(Details):

    def __init__(self, name, age, employee_id, department):
    
        super().__init__(name, age)
        
        self.employee_id = employee_id
        
        self.department = department

    def getEmployeeDetails(self):
    
        print(f"Employee Name: {self.getName()}")
        
        print(f"Age: {self.getAge()}")
        
        print(f"Employee ID: {self.employee_id}")
        
        print(f"Department: {self.department}")


class Patient(Details):

    def __init__(self, name, age, patient_id, disease):
    
        super().__init__(name, age)
        
        self.patient_id = patient_id
        
        self.disease = disease

    def getPatientDetails(self):
    
        print(f"Patient Name: {self.getName()}")
        
        print(f"Age: {self.getAge()}")
        
        print(f"Patient ID: {self.patient_id}")
        
        print(f"Disease: {self.disease}")


emp_name = input("Enter employee name: ")

emp_age = int(input("Enter employee age: "))

emp_id = input("Enter employee ID: ")

emp_dept = input("Enter department: ")

emp = Employee(emp_name, emp_age, emp_id, emp_dept)

pat_name = input("Enter patient name: ")

pat_age = int(input("Enter patient age: "))

pat_id = input("Enter patient ID: ")

pat_disease = input("Enter disease: ")

pat = Patient(pat_name, pat_age, pat_id, pat_disease)

print("\n--- Employee Details ---")

emp.getEmployeeDetails()

print("\n--- Patient Details ---")

pat.getPatientDetails()

## Sample Output

<img width="320" height="452" alt="Screenshot 2026-12-20 211622" src="https://github.com/user-attachments/assets/41acc7de-3fd8-4f85-837c-2617df9405f8" /><img width="335" height="446" alt="Screenshot 2026-12-20 211633" src="https://github.com/user-attachments/assets/7c8a9cc6-1523-412a-8423-e84e32875e11" />

