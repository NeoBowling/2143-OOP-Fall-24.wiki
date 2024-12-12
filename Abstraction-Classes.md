## Definition
#### An abstract class is a class with at least one pure virtual function. It can have both abstract (pure virtual) methods and concrete (implemented) methods.

## Examples
```
#include <iostream>
using namespace std;

class AbstractAnimal { // Abstract class
public:
    virtual void makeSound() = 0; // Pure virtual function
    void eat() {                 // Concrete function
        cout << "This animal eats food." << endl;
    }
    virtual ~AbstractAnimal() {}
};

class Dog : public AbstractAnimal {
public:
    void makeSound() override {
        cout << "Woof!" << endl;
    }
};

int main() {
    AbstractAnimal* animal = new Dog();
    animal->makeSound(); // Outputs: Woof!
    animal->eat();       // Outputs: This animal eats food.
    delete animal;
    return 0;
}

```