## Definition
#### Access modifiers control the visibility and accessibility of members (attributes and methods) of a class. The three access modifiers are

## Examples
```
#include <iostream>
using namespace std;

class Base {
private:
    int privateData; // Only accessible within the Base class

protected:
    int protectedData; // Accessible within Base and its derived classes

public:
    int publicData; // Accessible from anywhere

    // Public methods to modify/access private members
    void setPrivateData(int value) {
        privateData = value;
    }

    int getPrivateData() const {
        return privateData;
    }
};
```