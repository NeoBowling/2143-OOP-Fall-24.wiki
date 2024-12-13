## Definition
#### Templates allow the creation of generic classes and functions that can operate with any data type. They enable type-independent programming, making the code more reusable and flexible. There are function templates and class templates.

#### Template Specialization
* Template specialization allows creating a custom implementation for a specific data type.

### Advantages of Templates
1. Code Reusability: Write once, use for any data type.
2. Type Safety: Type errors are caught at compile time.
3. Performance: No runtime overhead as templates are resolved at compile time.

## Examples
Function Template: 
```
#include <iostream>
using namespace std;

template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Integer addition: " << add(5, 3) << endl;
    cout << "Double addition: " << add(2.5, 1.5) << endl;

    return 0;
}

```
Class templates: 
```
#include <iostream>
using namespace std;

template <typename T>
class Box {
    T data;

public:
    Box(T val) : data(val) {}
    T getData() { return data; }
};

int main() {
    Box<int> intBox(100);
    Box<double> doubleBox(10.5);

    cout << "Integer Box: " << intBox.getData() << endl;
    cout << "Double Box: " << doubleBox.getData() << endl;

    return 0;
}

```