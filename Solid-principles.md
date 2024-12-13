## Definition
#### The Solid principles are a set of five design principles in object-oriented programming aimed at creating software that is easy to maintain, extend, and understand. Each principle addresses a specific problem in software design, ensuring scalability and reducing the risk of introducing bugs.

### SOLID Acronym
- S - Single Responsibility Principle (SRP)
- O - Open/Closed Principle (OCP)
- L - Liskov Substitution Principle (LSP)
- I - Interface Segregation Principle (ISP)
- D - Dependency Inversion Principle (DIP)

## Examples
* SRP

```
class Report {
public:
    void generateReport() {
        cout << "Generating Report" << endl;
    }

    void printReport() {
        cout << "Printing Report" << endl;
    }
};

```
* OCP
```
class PaymentProcessor {
public:
    virtual void processPayment() = 0; // Open for extension
};

class CreditCardPayment : public PaymentProcessor {
public:
    void processPayment() override {
        cout << "Processing credit card payment" << endl;
    }
};

class PayPalPayment : public PaymentProcessor {
public:
    void processPayment() override {
        cout << "Processing PayPal payment" << endl;
    }
};

```

* LSP
```
class Bird {
public:
    virtual void move() = 0; // Generalized behavior
};

class Sparrow : public Bird {
public:
    void move() override {
        cout << "Sparrow is flying" << endl;
    }
};

class Penguin : public Bird {
public:
    void move() override {
        cout << "Penguin is swimming" << endl;
    }
};

```

* ISP
```
class Printable {
public:
    virtual void print() = 0;
};

class Scannable {
public:
    virtual void scan() = 0;
};

class SimplePrinter : public Printable {
public:
    void print() override {
        cout << "Printing..." << endl;
    }
};

class MultiFunctionPrinter : public Printable, public Scannable {
public:
    void print() override {
        cout << "Printing..." << endl;
    }

    void scan() override {
        cout << "Scanning..." << endl;
    }
};

```

* DIP
```
class InputDevice {
public:
    virtual void input() = 0;
};

class Keyboard : public InputDevice {
public:
    void input() override {
        cout << "Keyboard input" << endl;
    }
};

class Computer {
    InputDevice* device;

public:
    Computer(InputDevice* dev) : device(dev) {}
    void start() {
        device->input();
    }
};

int main() {
    Keyboard keyboard;
    Computer comp(&keyboard);
    comp.start();
    return 0;
}

```