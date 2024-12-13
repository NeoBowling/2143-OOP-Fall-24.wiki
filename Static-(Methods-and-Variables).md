## Definition
#### A static variable in a class is shared among all objects of the class. It is initialized only once and retains its value across all instances of the class.

### Key Features of Static Variables
1. Shared Memory: Only one copy exists for all objects.
2. Class-Level Scope: Associated with the class, not with specific objects.
3. Initialization: Must be explicitly initialized outside the class.
4. Lifetime: It exists for the lifetime of the program.


#### A static method in a class can be called without creating an instance of the class. These methods can only access static variables or other static methods because they don't operate on any specific object.

### Key Features of Static Methods
1. No Object Context: Can be called using the class name.
2. Cannot Access Instance Variables: Because they are not tied to any object.
3. Utility Functions: Often used for utility operations or accessing static variables.

## Examples
* Static Variables

```
#include <iostream>
using namespace std;

class Counter {
private:
    static int count; // Static variable declaration

public:
    Counter() {
        count++; // Increment static count for each object created
    }

    static int getCount() { // Static method to access static variable
        return count;
    }
};

// Initialize static variable outside the class
int Counter::count = 0;

int main() {
    Counter obj1, obj2, obj3; // Creating multiple objects

    cout << "Number of objects created: " << Counter::getCount() << endl;

    return 0;
}

```

* Static Method
```
#include <iostream>
using namespace std;

class Math {
public:
    static int square(int num) { // Static method
        return num * num;
    }
};

int main() {
    // Calling static method using class name
    cout << "Square of 5: " << Math::square(5) << endl;

    return 0;
}

```