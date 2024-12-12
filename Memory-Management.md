## Definition
#### Memory Management involves the allocation, use, and deallocation of memory during the execution of a program. Proper memory management ensures efficient use of memory resources and prevents issues like memory leaks, dangling pointers, or undefined behavior.

### Avoid Memory Leaks:

#### A memory leak occurs when allocated memory is not freed.
- Always use delete (or free) for memory allocated with new (or malloc).
#### Avoid Dangling Pointers:

- A dangling pointer points to memory that has already been deallocated.
Set pointers to nullptr after delete.

#### New Operator
- Allocates memory on the go 
#### Delete Operator 
- Frees memory allocated with new
#### Pointers
- It allows you to keep track of dynamically allocated data
## Examples
#### Memory Leak
```
int* ptr = new int(42); // Allocated memory
// No delete => Memory leak

```
Dangling Pointers
```
int* ptr = new int(42);
delete ptr;         // Memory deallocated
cout << *ptr;       // Accessing deallocated memory (undefined behavior)
ptr = nullptr;      // Fix: Nullify pointer
```