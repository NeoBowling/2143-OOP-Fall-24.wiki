Pointers 
Delete 
New 
## Definition
#### A class is a blueprint or template for creating objects. It defines the properties (attributes) and behaviors (methods) that the objects created from the class will have.

## Examples
```
class ClassName {
private:
    // Private attributes (not directly accessible outside the class)
    int attribute1;

public:
    // Constructor to initialize objects
    ClassName(int value) {
        attribute1 = value;
    }

    // Public method to access or modify attributes
    void display() {
        cout << "Attribute1: " << attribute1 << endl;
    }
};

```