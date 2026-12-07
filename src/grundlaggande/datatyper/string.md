# String

En string är en text – en serie tecken efter varandra.

```cpp
#include <string>

string s = "Hello";
```

För att man ska kunna

## C-style strings

Innan C++ var alla strings arrayer av chars, alltså listor av tecken.

```cpp
 char s[] = "Hello";
```

En C-style string är mer begränsad, håller t.ex. inte reda på sin egen längd på samma sätt och är ofta mer svåranvända. Men de förekommer fortfarande, och ofta när man skriver en string utan att uttryckligen lagra den i en string-variabel, så blir det en C-style string.

## Length

Length är en egenskap alla strings har. Det är en int som innehåller det antal tecken stringen har.

<pre class="language-cpp"><code class="lang-cpp"><strong>std::cout &#x3C;&#x3C; "Texten " &#x3C;&#x3C; s &#x3C;&#x3C; " har " &#x3C;&#x3C; s.length &#x3C;&#x3C; " tecken" &#x3C;&#x3C; std::endl;
</strong></code></pre>

## `\` – specialtecken

Om man skriver `\` i en string så kommer tecknet efter att tolkas som ett specialtecken. Det vanligaste är `\n`, som är en newline (ny rad).

```csharp
std::cout << "Detta är första raden.\nDetta är andra raden." << std::endl;   
```

## `R"()"` – raw literal strings

Väldigt praktiskt för ASCII-art och andra strings som har flera rader.

Om man använder R före en string, och dessutom använder () direkt innanför "":

* Alla tecken inklusive `"` och `\` tolkas som vanliga tecken snarare än kommandon.

```cpp
std::cout << R"(
          _  .   .   .
        .' '; '-' '-'|-.
      (     '------.'  )
        ;            \ /
        :     '   ' |/
        '._._       \    .;
        .-'   ;--.    '--' /
      /      \-'---.___.'
      |     / 7 \(>o<) /\
      |     | \ |  . \   \
      |=====|   |  .  \ |-)
      |-'-'   ./_.-._.\|"
      '-.----'        |
        |       |     |
        |     | |   | |
        |_____|_|___|_|
        (-------',----'.
          '-'-----'-----'         
    )" << std::endl;
```
