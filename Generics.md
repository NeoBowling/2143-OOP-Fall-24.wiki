## Definition
#### Generics in programming refer to techniques for writing reusable and type-independent code. In C++, templates are the primary mechanism for implementing generics. Templates allow functions and classes to operate with generic types, enabling code reuse and type safety.

## Examples
```
#include <iostream>
using namespace std;

// Template function
template <typename T>
T add(T a, T b) {
    return a + b;
}

int main() {
    cout << "Addition of integers: " << add(3, 5) << endl;       // T is int
    cout << "Addition of doubles: " << add(2.5, 3.7) << endl;   // T is double
    cout << "Addition of strings: " << add(string("Hello, "), string("World!")) << endl; // T is string
    return 0;
}

```