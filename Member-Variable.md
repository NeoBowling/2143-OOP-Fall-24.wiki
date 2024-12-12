## Definition
#### 
A member variable (or field) is a variable that is declared within a class and is a part of the class definition. Member variables can belong either to an instance of the class (instance variables) or to the class itself (static variables).

## Examples
```
#include <iostream>
using namespace std;

class Employee {
private:
    string name;         // Instance variable (member variable)
    int id;              // Instance variable (member variable)
    static int count;    // Static member variable

public:
    // Constructor to initialize instance variables
    Employee(string n, int i) : name(n), id(i) {
        count++;  // Increment static member variable
    }

    // Method to display details
    void display() {
        cout << "Employee Name: " << name << ", ID: " << id << endl;
    }

    // Static method to access static variable
    static int getCount() {
        return count;
    }
};

// Initialize the static member variable
int Employee::count = 0;

int main() {
    Employee emp1("Alice", 101);
    Employee emp2("Bob", 102);

    emp1.display();
    emp2.display();

    cout << "Total Employees: " << Employee::getCount() << endl;

    return 0;
}


```