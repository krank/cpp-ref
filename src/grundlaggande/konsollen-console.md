# Input/output

## iostream

Skriv in `#include <iostream>` högst upp i filen för att få tillgång till **cout** och **cin**.

### cout

Skriver ut något till konsolen

```csharp
std::cout << "Hello!";
```

Observera att man alltså använder << för att "flytta in" texten in i cout, som sedan skriver ut resultatet. Man kan sätta ihop flera saker man vill skriva ut så här:

```cpp
int hp = 100;

std::cout << "You have " << hp << " hit points left.";
```

### endl

En radbrytning – praktiskt om du vill skriva ut något som en rad, och låta nästa output hamna på nästa rad.

```csharp
std::cout << "Hello" << std::endl;
std::cout << "World" << std::endl;
```

### cin

Läser in något från användaren och väntar på Enter-tryckning. Skickar ut resultatet, som kan flyttas via >> till en variabel.

```cpp
string answer;
cin >> answer;
```

Cin kan även läsa in andra datatyper, t.ex. int eller float

```cpp
int guess;
cin >> guess;
```

## Färg via ANSI

ANSI är en gammal textstandard, med koder som fortfarande kan användas för att formatera text i konsolen. Man börjar varje kommando med `\x1b[`, följt av en siffra och sedan `m`. [En komplett lista finns här](https://gist.github.com/raghav4/48716264a0f426cf95e4342c21ada8e7).

I exemplet nedan används alltså `\x1b[34m` för att aktivera blå färg, och sedan används `\x1b[0m` för att återgå till normal färg.

```cpp
cout << "Här är \x1b[34mBlå\x1b[0m färg" << endl;
```
