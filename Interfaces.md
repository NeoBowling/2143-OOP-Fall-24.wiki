## Definition
#### an interface is usually represented by a class with all pure virtual functions (no concrete implementation). Interfaces only define the "contract" that derived classes must follow.

## Examples
```
#include <iostream>
using namespace std;

class AnimalInterface { // Interface
public:
    virtual void makeSound() = 0; // Pure virtual function
    virtual ~AnimalInterface() {}
};

class Cat : public AnimalInterface {
public:
    void makeSound() override {
        cout << "Meow!" << endl;
    }
};

int main() {
    AnimalInterface* animal = new Cat();
    animal->makeSound(); // Outputs: Meow!
    delete animal;
    return 0;
}
```