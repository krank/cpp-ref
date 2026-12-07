# Datatyper \[…]

## int

Integer, heltal.

```cpp
int x = 3;
```

## string

En string är en text – en serie tecken efter varandra. I C++ finns två sorters strings – "gamla" strings som språket ärvt från C, och "nya" strings som kommer med C++.

```cpp
char s1[] = "Hello"; // Gammal C-style string

std::string s2 = "Hello"; // nya C++-strings, kräver #include <strings>
```

För att man ska kunna använda C++-strings måste man skriva `#include <string>` högst upp i sin fil.

[Mer om strings finns här](../string-manipulering.md)

## float

Flyttal, decimaltal.

```csharp
float y = 3.4692;
```

## double

Decimaltal som kan innehålla större tal – dubbelt så stora som floats.

```csharp
double x = 7.892;
```

## bool

Boolskt värde, är antingen true eller false.

```csharp
bool z = true;
```

## char

Ett tecken.

```csharp
char c = 'ä';
```

### is…

Det finns flera metoder för att undersöka char-tecken. Till exempel:

```csharp
isdigit(c) // true om c är en siffra
isalpha(c) // true om c är en bokstav
isalnum(c) // true om c är en siffra eller en bokstav
isupper(c) // true om c är en STOR BOKSTAV
isblank(c) // true om c är ett mellanslag, en tabb eller en radbrytning
```

## Void

Void är egentligen inte en datatyp – det är mer ett ord som används när man specifikt inte förväntar sig någon data. Void används bara som returdatatyp för [metoder ](../metoder.md)som inte ska returnera något.
