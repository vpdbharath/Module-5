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
        print("\n--- Employee Details ---")
        print("Name        :", self.getName())
        print("Age         :", self.getAge())
        print("Employee ID :", self.employee_id)
        print("Department  :", self.department)


class Patient(Details):
    def __init__(self, name, age, patient_id, disease):
        super().__init__(name, age)
        self.patient_id = patient_id
        self.disease = disease

    def getPatientDetails(self):
        print("\n--- Patient Details ---")
        print("Name       :", self.getName())
        print("Age        :", self.getAge())
        print("Patient ID :", self.patient_id)
        print("Disease    :", self.disease)


# Input for Employee
print("Enter Employee Details")
e_name = input("Name: ")
e_age = int(input("Age: "))
e_id = input("Employee ID: ")
e_dept = input("Department: ")

# Input for Patient
print("\nEnter Patient Details")
p_name = input("Name: ")
p_age = int(input("Age: "))
p_id = input("Patient ID: ")
p_disease = input("Disease: ")

# Create objects
emp = Employee(e_name, e_age, e_id, e_dept)
pat = Patient(p_name, p_age, p_id, p_disease)

# Display details
emp.getEmployeeDetails()
pat.getPatientDetails()
## Sample Output
Enter Employee Details
Name: Arun Kumar
Age: 32
Employee ID: E101
Department: Finance

Enter Patient Details
Name: Priya Sharma
Age: 45
Patient ID: P2045
Disease: Diabetes

--- Employee Details ---
Name        : Arun Kumar
Age         : 32
Employee ID : E101
Department  : Finance

--- Patient Details ---
Name       : Priya Sharma
Age        : 45
Patient ID : P2045
Disease    : Diabetes

Result
The program demonstrates hierarchical inheritance: Employee and Patient both derive from the single base class Details. They reuse its name and age attributes and its getName() and getAge() methods, and each adds its own attributes and display method.
