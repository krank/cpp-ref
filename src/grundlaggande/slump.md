# Slump

## rand()

Metoden rand() slumpar ett heltal (en integer) mellan 0 och maxvärdet för integers.

```cpp
#include <cstdlib>

//---

int r = rand();
```

För att skapa ett slumptal mellan 0 och ett maxvärde du själv bestämmer, kan du använda [modulus](operatorer.md#modulus):

```cpp
#include <cstdlib>

//---

int r = rand() % 100; // Ger ett slumptal mellan 0 och 100
```

## srand()

I vanliga fall ger `rand()` alltid samma slumptal i samma ordning. För att fixa det kan man "seed:a" slumpgeneratorn genom att använda vad klockan är  – via `time()`.

```cpp
#include <cstdlib>
#include <ctime>

//---

srand(time(0));
int r = rand()
```

`rand()` är nämligen inte _riktig_ slump – bara s.k pseudoslump. Det är en algoritm – en formel – som alltid ger ifrån sig samma tal i samma ordning om man ger den samma startvärde (seed). Genom att ge den klockans nuvarande värde blir det väldigt svårt för användaren/spelaren att förutsäga vilka tal som kommer.

## \<random>

`rand()` ger egentligen inte speciellt bra slump – vill man ha mer "pålitlig" slump där alla siffror är lika sannolika och där risken får upprepningar är lägre så kan man vända klassen **mt19937** från biblioteket `<random>`.

```cpp
#include <random>
#include <ctime>

//---

std::mt19937 rnd(time(0));
int r = rnd();
```
