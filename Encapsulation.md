## Definition
#### Encapsulation is one of the fundamental principles of object-oriented programming (OOP). It involves bundling the data (attributes) and the methods (functions) that operate on the data into a single unit, typically a class. Additionally, encapsulation controls access to the data by restricting it through access modifiers.

### Key Concepts of Encapsulation
#### Data Hiding:

Internal details of the class are hidden from the outside world.
Only selected information is exposed via public methods.
#### Controlled Access:

Access to class attributes is controlled using access modifiers (private, protected, and public).
#### Improved Security:

Protects the object’s state from unintended interference and misuse.
#### Implementation Independence:

The internal implementation of the class can be changed without affecting its usage by external code.
## Examples
```
#include <iostream>
#include <string>
using namespace std;

class BankAccount {
private:
    // Private data members
    string accountHolderName;
    double balance;

public:
    // Constructor to initialize the account
    BankAccount(string name, double initialBalance) {
        accountHolderName = name;
        balance = initialBalance > 0 ? initialBalance : 0; // Ensuring no negative balance
    }

    // Public method to deposit money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: $" << amount << endl;
        } else {
            cout << "Invalid deposit amount." << endl;
        }
    }

    // Public method to withdraw money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrew: $" << amount << endl;
        } else {
            cout << "Invalid withdrawal amount or insufficient balance." << endl;
        }
    }

    // Public method to display account details
    void displayAccountDetails() const {
        cout << "Account Holder: " << accountHolderName << endl;
        cout << "Current Balance: $" << balance << endl;
    }
};

int main() {
    // Creating a bank account object
    BankAccount account("John Doe", 1000);

    // Accessing the account through public methods
    account.displayAccountDetails();
    account.deposit(500);
    account.withdraw(300);
    account.withdraw(1500); // Invalid withdrawal
    account.displayAccountDetails();

    return 0;
}


```