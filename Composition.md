## Definition
#### Composition is a design principle where a class is made up of one or more objects of other classes as its members. It represents a "has-a" relationship

#### We choose composition over inheritance
### "Has-a" Relationship:
For example, a Car "has a" Engine.

### Reusability:

Classes can use existing classes as components, promoting code reuse.
### Encapsulation:

Internal details of the member objects are hidden from the outside.

### Lifetime Management:

The lifetime of member objects is tied to the containing object when they are created within it.

## Examples
```
#include <iostream>
#include <string>
using namespace std;

// Engine class
class Engine {
private:
    int horsepower;

public:
    // Constructor
    Engine(int hp) : horsepower(hp) {}

    // Method to display engine details
    void display() const {
        cout << "Engine Horsepower: " << horsepower << endl;
    }
};

// Car class that "has a" Engine
class Car {
private:
    string model;
    Engine engine;  // Composition: Car has an Engine

public:
    // Constructor to initialize Car and Engine
    Car(string m, int hp) : model(m), engine(hp) {}

    // Method to display car details
    void display() const {
        cout << "Car Model: " << model << endl;
        engine.display();  // Delegating to Engine's display method
    }
};

int main() {
    // Creating a Car object
    Car car("Toyota Corolla", 130);

    // Displaying car details
    car.display();

    return 0;
}

```