## Definition
#### Design patterns are reusable solutions to common problems in software design. They provide templates for solving issues related to object creation, structure, and behavior in a way that promotes reusability, flexibility, and maintainability.

## Categories of Design Patterns
### Creational Patterns:

Focus on object creation mechanisms to ensure flexibility and reuse.
#### Examples:
* Singleton
* Factory Method
* Abstract Factory
* Builder
* Prototype

### Structural Patterns:

Deal with object composition and relationships to build flexible and scalable structures.
#### Examples:
* Adapter
* Bridge
* Composite
* Decorator
* Facade
* Flyweight
* Proxy
### Behavioral Patterns:

Focus on communication and interaction between objects.
#### Examples:
* Observer
* Strategy
* State
* Command
* Mediator
* Memento
* Iterator
* Visitor
## Examples
#### Singleton Pattern
* The Singleton Pattern ensures that a class has only one instance and provides a global point of access to it.
```
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance;  // Static instance pointer
    int data;

    // Private constructor to prevent external instantiation
    Singleton() : data(0) {}

public:
    // Method to access the single instance
    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

    // Getter and Setter for data
    int getData() const { return data; }
    void setData(int value) { data = value; }
};

// Initialize the static member
Singleton* Singleton::instance = nullptr;

int main() {
    // Accessing the Singleton instance
    Singleton* singleton1 = Singleton::getInstance();
    singleton1->setData(42);

    Singleton* singleton2 = Singleton::getInstance();
    cout << "Singleton Data: " << singleton2->getData() << endl; // Outputs: 42

    return 0;
}

```
#### Observer Pattern (Behavioral)
* The Observer Pattern allows one object (subject) to notify multiple dependent objects (observers) about changes in its state.

```
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Abstract Observer
class Observer {
public:
    virtual void update(const string& message) = 0;
};

// Concrete Observer
class ConcreteObserver : public Observer {
private:
    string name;

public:
    ConcreteObserver(const string& observerName) : name(observerName) {}
    void update(const string& message) override {
        cout << name << " received message: " << message << endl;
    }
};

// Subject
class Subject {
private:
    vector<Observer*> observers;

public:
    void attach(Observer* observer) {
        observers.push_back(observer);
    }

    void detach(Observer* observer) {
        observers.erase(remove(observers.begin(), observers.end(), observer), observers.end());
    }

    void notify(const string& message) {
        for (Observer* observer : observers) {
            observer->update(message);
        }
    }
};

int main() {
    // Create subject
    Subject subject;

    // Create observers
    ConcreteObserver observer1("Observer 1");
    ConcreteObserver observer2("Observer 2");

    // Attach observers to the subject
    subject.attach(&observer1);
    subject.attach(&observer2);

    // Notify observers
    subject.notify("Hello, Observers!");

    return 0;
}
```
#### Strategy Pattern (behavioral)
* The Strategy Pattern allows a family of algorithms to be defined and made interchangeable dynamically.
```
#include <iostream>
using namespace std;

// Strategy interface
class Strategy {
public:
    virtual void execute() = 0;
};

// Concrete strategies
class ConcreteStrategyA : public Strategy {
public:
    void execute() override {
        cout << "Executing Strategy A" << endl;
    }
};

class ConcreteStrategyB : public Strategy {
public:
    void execute() override {
        cout << "Executing Strategy B" << endl;
    }
};

// Context
class Context {
private:
    Strategy* strategy;

public:
    Context(Strategy* strat) : strategy(strat) {}

    void setStrategy(Strategy* strat) {
        strategy = strat;
    }

    void executeStrategy() {
        strategy->execute();
    }
};

int main() {
    ConcreteStrategyA strategyA;
    ConcreteStrategyB strategyB;

    Context context(&strategyA);
    context.executeStrategy(); // Outputs: Executing Strategy A

    context.setStrategy(&strategyB);
    context.executeStrategy(); // Outputs: Executing Strategy B

    return 0;
}

```
