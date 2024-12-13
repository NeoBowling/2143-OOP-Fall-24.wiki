## Definition
#### The virtual keyword is used in object-oriented programming to enable runtime polymorphism. It allows a function in a base class to be overridden in a derived class and ensures the correct function is called for an object, regardless of the type of reference (or pointer) used.

#### Virtual Functions:

* Declared using the virtual keyword in the base class.
* Allows derived classes to override the function.
* The function that gets executed is determined by the type of the object (at runtime), not by the type of the pointer/reference (at compile-time).\

#### Pure Virtual Functions:

- Declared by assigning = 0 in the base class.
- Makes a class abstract, which means it cannot be instantiated directly.

## Examples
Virtual Function: 
```
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() { // Virtual function
        cout << "Animal speaks" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override { // Overriding the base class function
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override { // Overriding the base class function
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* animalPtr;

    Dog dog;
    Cat cat;

    animalPtr = &dog;
    animalPtr->speak(); // Calls Dog's speak

    animalPtr = &cat;
    animalPtr->speak(); // Calls Cat's speak

    return 0;
}

```
Pure Virtual Function: 
```
#include <iostream>
using namespace std;

class Shape {
public:
    virtual void draw() = 0; // Pure virtual function
};

class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing Circle" << endl;
    }
};

class Square : public Shape {
public:
    void draw() override {
        cout << "Drawing Square" << endl;
    }
};

int main() {
    Shape* shapePtr;

    Circle circle;
    Square square;

    shapePtr = &circle;
    shapePtr->draw(); // Calls Circle's draw

    shapePtr = &square;
    shapePtr->draw(); // Calls Square's draw

    return 0;
}

```