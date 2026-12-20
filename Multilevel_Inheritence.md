# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
class Parent:
    def __init__(self, name):
        self.name = name

    def getName(self):
        return self.name


class Child(Parent):
    def __init__(self, name, age):
        super().__init__(name)
        self.age = age

    def getAge(self):
        return self.age


class Grandchild(Child):
    def __init__(self, name, age, location):
        super().__init__(name, age)
        self.location = location

    def getLocation(self):
        return self.location


name = input("Enter name: ")
age = int(input("Enter age: "))
location = input("Enter location: ")

g = Grandchild(name, age, location)

print("Name:", g.getName())
print("Age:", g.getAge())
print("Location:", g.getLocation())

## Sample Output
Enter name: Priya
Enter age: 21
Enter location: Chennai
Name: Priya
Age: 21
Location: Chennai

Result
The program defined three classes in a multilevel inheritance chain: Parent stores the name, Child inherits from Parent and adds the age, and Grandchild inherits from Child and adds the location. Each child class calls super().__init__() to initialize the attributes of its parent. Because of this chain, the Grandchild object g could use getName(), getAge() and getLocation() together. For the inputs Priya, 21 and Chennai, all three details were displayed correctly. Thus, the program was executed successfully and the output was verified.
