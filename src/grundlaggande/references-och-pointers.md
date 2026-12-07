# References och pointers

## &-tecknet

### Referensvariabel

När man använder &-tecknet när man **deklarerar** en variabel, så kommer den variabeln att vara en referens till en annan variabel – man kan säga att den blir ett "alias" till den första variabeln.

```cpp
int i = 5;

int& j = i;

std::cout << j << endl; // Skriver ut "5"

j = 7;

std::cout << i << endl; // skriver ut "7".

// j har inget eget värde, utan när man läser/skriver till den så är det i man 
//  egentligen använder.
```

### Address

När man skriver &-tecknet framför en redan existerande variabel, så får man dess minnesaddress istället för dess innehåll/värde.

```cpp
int i = 5;

std::cout << i << std::endl; // skriver ut "5"
std::cout << &i << std::endl; // skriver ut t.ex. 0x5ffe7c
```

## \*-tecknet

### Pekarvariabel

När man använder \*-tecknet när man deklarerar en variabel, så kommer den variabeln att innehålla adressen till ett värde istället för att innehålla själva värdet.

```cpp
int i = 5;

int* j = &i; // gör så att j pekar mot i:s adress

std::cout << j << std::endl; // skriver ut t.ex. 0x5ffe7c
```

### Dereferencing

När man använder &-tecknet framför en pekarvariabel så "av-referensas" den, det betyder att man arbetar med värdet som finns på adressen som sparats i pekarvariabeln. Så om pekaren pekar på adress 0x5ffe7c och det på den adressen finns siffran 67, så är det 67 man får när man dereferencar pekaren.

```cpp
int i = 5;

int* j = &i; // gör så att j pekar mot i:s adress

std::cout << j << std::endl; // skriver ut t.ex. 0x5ffe7c
std::cout << *j << std::endl; // skriver ut "5"
```

## Pointers vs references

Den stora skillnaden mellan pointer-variabler och reference-variabler är att en reference alltid pekar på en annan _variabel_, medan en pointer pekar på en plats i _minnet_. Man kan också peka om en pekarvariabel så att den pekar på en annan adress, medan referensvariabler inte kan ändras i efterhand.
