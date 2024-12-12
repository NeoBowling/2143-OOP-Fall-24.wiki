## Definition
#### File I/O (Input/Output) in Object-Oriented Programming (OOP) is used to read from and write to files while maintaining the encapsulation and modularity of OOP principles. In C++, the <fstream> library provides functionality for file handling.

## Examples
```
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Student {
private:
    string name;
    int age;

public:
    // Constructor
    Student(string n, int a) : name(n), age(a) {}

    // Save student details to a file
    void saveToFile(const string& filename) {
        ofstream outFile(filename, ios::app); // Open file in append mode
        if (outFile.is_open()) {
            outFile << name << "," << age << endl;
            outFile.close();
            cout << "Record saved to file." << endl;
        } else {
            cerr << "Unable to open file for writing!" << endl;
        }
    }

    // Read and display student records from a file
    static void displayRecords(const string& filename) {
        ifstream inFile(filename);
        if (inFile.is_open()) {
            string line;
            cout << "Student Records:" << endl;
            while (getline(inFile, line)) {
                cout << line << endl;
            }
            inFile.close();
        } else {
            cerr << "Unable to open file for reading!" << endl;
        }
    }
};

int main() {
    // Creating student objects
    Student s1("Alice", 20);
    Student s2("Bob", 22);

    // File to store student records
    string filename = "students.txt";

    // Save records to the file
    s1.saveToFile(filename);
    s2.saveToFile(filename);

    // Display records from the file
    Student::displayRecords(filename);

    return 0;
}


```