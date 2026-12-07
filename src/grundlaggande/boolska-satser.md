# Boolska satser

En boolsk sats är en formel som resulterar i antingen ett sant eller ett falskt värde – ett [bool](datatyper/#bool)-värde.

```csharp
int i = rand() % 10;

// Den boolska satsen blir true om i är högre än 2 och samtidigt lägre än 8.
// Resultatet av den boolska satsen sparas i result
bool result = i > 2 && i < 8;
```

Man kan inkludera allt möjligt – jämförelser med [boolska ](operatorer.md#boolska)och [logiska ](operatorer.md#logiska)operatorer, bool-variabler, metoder som returnerar boolska värden.

```csharp
bool jumpThisFrame = IsGrounded() && hasReleasedJumpButton && jumpCharge > 0;
```

Boolska satser används ofta i if-satser, while-loopar och liknande för att _göra flera jämförelser samtidigt_.

```csharp
int r = 0;

// En loop som körs så länge det framslumpade värdet i variabeln r
//  är mindre än 2 eller större än 8
while (r < 2 || r > 8)
{
  r = rand() % 10;
}
```

Det är en teknik som ofta används som del av när man vill [begränsa input](../tekniker/begraensa-input.md) för användaren
