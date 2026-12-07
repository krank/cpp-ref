# Namespaces

I C++ används _namespaces_ för att separera olika kategorier av funktioner och klasser – syftet är framför allt att undvika s.k. namnkollisioner – där två saker får samma namn.

För att använda något som befinner sig i ett annat namespace kan man skriva namespacets namn följt av :: och sedan det man vill komma åt.

```
std::cout << "Hello, World" << std::endl;
```

## Using

Genom using-statements för specifika identifiers kan man göra så man slipper skriva namespacets namn och :: varje gång.

```cpp
using std::cout;
using std::endl;

cout << "Hello, World" << endl;
```

Man kan också använda using på ett helt namespace samtidigt. Det är inte rekommenderat, eftersom det ökar risken för namnkollisioner.

```cpp
using namespace std;

cout << "Hello, World" << endl;
```

## Std

Std är det namespace där allt som kommer från C++ "standard library" ligger, till exempel cout och cin.

```cpp
#include <iostream>

std::cout << "Hello, World" << endl;
```
