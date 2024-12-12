## Definition
#### Collections are implemented using the Standard Template Library (STL), which provides various types of containers, including:
### Types of Containers

#### Sequential Containers:

Store elements in a linear order.
Examples: vector, deque, list, array.

#### Associative Containers:

Store elements in a sorted order (based on keys).
Examples: set, map, multiset, multimap.

#### Unordered Containers:

Store elements in an unsorted order but provide fast lookup.
Examples: unordered_set, unordered_map, unordered_multiset, unordered_multimap.

#### Iterators are objects that act as pointers to elements in a container. They allow you to traverse through a collection systematically.

#### Types of Iterators
**Input Iterator:** Read data from the container.
**Output Iterator:** Write data to the container.
**Forward Iterator:** Move forward through the container.
**Bidirectional Iterator:** Move both forward and backward.
**Random Access Iterator:** Access elements in any order (like pointers).

#### Common Iterator Operations
**begin():** Returns an iterator pointing to the first element.
**end():** Returns an iterator pointing one past the last element.
**++it:** Moves to the next element.
**--it:** Moves to the previous element (bidirectional iterators).
**it:** Access the value at the iterator's position.

## Examples
### Using Vectors with Iterators 
```
#include <iostream>
#include <vector>
using namespace std;

int main() {
    // Creating a vector (collection)
    vector<int> numbers = {10, 20, 30, 40, 50};

    // Using an iterator to traverse the vector
    cout << "Elements in the vector:" << endl;
    for (vector<int>::iterator it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " "; // Accessing the value using the iterator
    }
    cout << endl;

    // Modifying elements using the iterator
    for (vector<int>::iterator it = numbers.begin(); it != numbers.end(); ++it) {
        *it += 5; // Incrementing each value by 5
    }

    // Displaying modified elements
    cout << "Modified elements in the vector:" << endl;
    for (auto it = numbers.begin(); it != numbers.end(); ++it) {
        cout << *it << " ";
    }
    cout << endl;

    return 0;
}

```
### Using a Map with Iterators
```
#include <iostream>
#include <map>
using namespace std;

int main() {
    // Creating a map (collection)
    map<string, int> ages;
    ages["Alice"] = 25;
    ages["Bob"] = 30;
    ages["Charlie"] = 35;

    // Using an iterator to traverse the map
    cout << "Elements in the map:" << endl;
    for (map<string, int>::iterator it = ages.begin(); it != ages.end(); ++it) {
        cout << it->first << ": " << it->second << endl; // Access key and value
    }

    return 0;
}

```