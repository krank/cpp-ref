# Använda andra filer (#include)

## #include

Skrivs högst upp i en cpp- eller h-fil för att deklarera att innehållet i en viss fil ska användas. Innehållet i den filen kopieras då in i den här filen när programmet kompileras.

{% code lineNumbers="true" %}
```csharp
#include "otherfile.cpp"
```
{% endcode %}

## #pragma once

Skrivs högst upp i en fil för att säkerställa att den filen bara inkluderas en gång.

{% code title="hello.cpp" lineNumbers="true" %}
```cpp
#pragma once
#include <iostream>

void Hello()
{
  cout << "Hello!" << endl;
}
```
{% endcode %}

{% code title="hiya.cpp" lineNumbers="true" %}
```cpp
#include <hello.cpp>

voiid Hiya()
{
  Hello();
}
```
{% endcode %}

{% code title="main.cpp" lineNumbers="true" %}
```cpp
#include "hello.cpp"
#include "hiya.cpp"

Hello();
Hiya();
```
{% endcode %}

## Standardbiblioteket

C++ har ett stort _standardbibliotek_ som innehåller ett antal olika paket. Varje paket innehåller sedan funktioner och klasser som på något sätt hör ihop. paketet `string` ger till exempel tillgång till klassen `string`, och `iostream` get tillgång till bland annat `cin`, `cout` och `endl`.

```
#include <iostream>
#include <string>
#include <cstdlib>
#include <random>
#include <vector>
```
