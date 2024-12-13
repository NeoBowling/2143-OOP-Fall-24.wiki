## Definition
#### UML stands for Unified Modeling Language, which is a standardized modeling language used to visualize, specify, construct, and document the components of software systems. It provides various diagram types to represent the structure, behavior, and interaction within a system.
### Categories of UML Diagrams:

* Structural Diagrams: Focus on the static aspects of the system.
* Behavioral Diagrams: Emphasize the dynamic behavior of the system.
* Interaction Diagrams (a subset of Behavioral Diagrams): Focus on interactions among components.

### Modeling Process
1. Requirements Gathering: Identify use cases, actors, and system requirements.
2. System Design: Create class and component diagrams to model architecture.
3. Behavior Modeling: Use sequence, activity, and state diagrams to map interactions and workflows.
4. Implementation and Testing: Refine diagrams as the system evolves.
## Examples
Designing a banking system using UML:
```
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Class representing a Bank Account
class BankAccount {
private:
    string accountNumber;
    double balance;

public:
    // Constructor
    BankAccount(string accNum, double initialBalance)
        : accountNumber(accNum), balance(initialBalance) {}

    // Deposit Money
    void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            cout << "Deposited: $" << amount << " to account " << accountNumber << endl;
        } else {
            cout << "Invalid deposit amount!" << endl;
        }
    }

    // Withdraw Money
    void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            cout << "Withdrew: $" << amount << " from account " << accountNumber << endl;
        } else {
            cout << "Invalid or insufficient funds for withdrawal!" << endl;
        }
    }

    // Get Balance
    double getBalance() const {
        return balance;
    }

    // Get Account Number
    string getAccountNumber() const {
        return accountNumber;
    }
};

// Class representing a Customer
class Customer {
private:
    string name;
    vector<BankAccount> accounts;

public:
    // Constructor
    Customer(string customerName) : name(customerName) {}

    // Add Account
    void addAccount(BankAccount account) {
        accounts.push_back(account);
        cout << "Account " << account.getAccountNumber() << " added for " << name << endl;
    }

    // Display Customer Accounts
    void displayAccounts() const {
        cout << "Accounts for " << name << ":" << endl;
        for (const auto& account : accounts) {
            cout << "  - " << account.getAccountNumber()
                 << " (Balance: $" << account.getBalance() << ")" << endl;
        }
    }

    // Get Name
    string getName() const {
        return name;
    }
};

// Main Function
int main() {
    // Create customers
    Customer customer1("Alice");
    Customer customer2("Bob");

    // Create accounts
    BankAccount account1("ACC1001", 500.0);
    BankAccount account2("ACC1002", 1000.0);

    // Add accounts to customers
    customer1.addAccount(account1);
    customer2.addAccount(account2);

    // Perform transactions
    account1.deposit(200.0);
    account1.withdraw(100.0);

    account2.withdraw(500.0);
    account2.deposit(300.0);

    // Display account details
    customer1.displayAccounts();
    customer2.displayAccounts();

    return 0;
}


```