## Definition
#### Inheritance is a fundamental concept in Object-Oriented Programming (OOP) that allows a class (called the derived class or child class) to inherit properties and behaviors (data members and member functions) from another class (called the base class or parent class). It promotes code reuse and establishes a hierarchical relationship between classes.

### Types of Inheritance in C++
#### Single Inheritance:
A derived class inherits from one base class.
#### Multilevel Inheritance:
A class inherits from another derived class.
#### Multiple Inheritance:
A class inherits from two or more base classes.
#### Hierarchical Inheritance:
Multiple classes inherit from the same base class.
#### Hybrid Inheritance:
A combination of two or more types of inheritance.
## Examples
#### Single Inheritance
```
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    void bark() {
        cout << "The dog barks." << endl;
    }
};

int main() {
    Dog d;
    d.eat();  // Inherited from Animal
    d.bark(); // Specific to Dog
    return 0;
}


```
#### Multilevel Inheritance 
```
#include <iostream>
using namespace std;

// Base class
class Vehicle {
public:
    void start() {
        cout << "Vehicle started." << endl;
    }
};

// Intermediate derived class
class Car : public Vehicle {
public:
    void drive() {
        cout << "Car is driving." << endl;
    }
};

// Final derived class
class SportsCar : public Car {
public:
    void turbo() {
        cout << "Turbo mode activated!" << endl;
    }
};

int main() {
    SportsCar sc;
    sc.start(); // Inherited from Vehicle
    sc.drive(); // Inherited from Car
    sc.turbo(); // Specific to SportsCar
    return 0;
}

```
#### Multiple Inheritance
```
#include <iostream>
using namespace std;

// Base class 1
class Engine {
public:
    void startEngine() {
        cout << "Engine started." << endl;
    }
};

// Base class 2
class Wheels {
public:
    void rotateWheels() {
        cout << "Wheels are rotating." << endl;
    }
};

// Derived class
class Car : public Engine, public Wheels {
public:
    void drive() {
        cout << "Car is driving." << endl;
    }
};

int main() {
    Car c;
    c.startEngine();    // Inherited from Engine
    c.rotateWheels();   // Inherited from Wheels
    c.drive();          // Specific to Car
    return 0;
}

```
#### Hierarchical Inheritance
```
#include <iostream>
using namespace std;

// Base class
class Shape {
public:
    void setDimension(double d) {
        dimension = d;
    }

protected:
    double dimension;
};

// Derived class 1
class Circle : public Shape {
public:
    double calculateArea() {
        return 3.14159 * dimension * dimension;
    }
};

// Derived class 2
class Square : public Shape {
public:
    double calculateArea() {
        return dimension * dimension;
    }
};

int main() {
    Circle c;
    c.setDimension(5.0);
    cout << "Circle Area: " << c.calculateArea() << endl;

    Square s;
    s.setDimension(4.0);
    cout << "Square Area: " << s.calculateArea() << endl;

    return 0;
}

```
#### Hybrid Inheritance
```
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    void eat() {
        cout << "This animal eats food." << endl;
    }
};

// Intermediate derived class
class Mammal : virtual public Animal {
public:
    void walk() {
        cout << "This mammal walks." << endl;
    }
};

// Another intermediate derived class
class Bird : virtual public Animal {
public:
    void fly() {
        cout << "This bird flies." << endl;
    }
};

// Final derived class
class Bat : public Mammal, public Bird {
public:
    void sleep() {
        cout << "This bat sleeps upside down." << endl;
    }
};

int main() {
    Bat b;
    b.eat();  // No ambiguity due to virtual inheritance
    b.walk();
    b.fly();
    b.sleep();
    return 0;
}
```