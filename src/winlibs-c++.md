---
coverY: 0
layout:
  width: default
  cover:
    visible: false
    size: full
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# WinLibs C++

Det finns två sätt att installera WinLibs; det enklaste är via [winget](https://app.gitbook.com/s/pg3YsLHLKezhWCoP8skk/winget).

Oavsett vilket behöver du göra två saker:

* Installera WinLibs
* Lägga till WinLibs' bin-mapp till Windows' _Path_, så att du kan köra dess olika program var som helst ifrån.

## Installera via Winget

Starta en PowerShell-session som administratör – t.ex. genom att högerklicka på startmenyn och välja "Terminal (Admin)".

Kör kommandot:

```
winget install winlibs
```

### **Lägga till i Windows' Path:**

I samma PowerShell-session, kör följande:

```powershell
[Environment]::SetEnvironmentVariable("Path",[Environment]::GetEnvironmentVariable("Path", [EnvironmentVariableTarget]::User) + ";$($env:LOCALAPPDATA)\Microsoft\WinGet\Packages\BrechtSanders.WinLibs.POSIX.UCRT.LLVM_Microsoft.Winget.Source_8wekyb3d8bbwe\mingw64\bin",[EnvironmentVariableTarget]::User)
```

## Andra sätt att göra saker

<details>

<summary>Installera via zipfil</summary>

* Gå till [WinLibs hemsida](https://winlibs.com/).
* Scroll ner till "Release versions" och "UCRT runtime".
* Ladda ner zipfilen som hör till Win64, för den senaste versionen.
* Öppna zipfilen, packa upp mappen "mingw64" till hårddisken C:

### Lägga till i Windows' Path

Starta en PowerShell-session som administratör – t.ex. genom att högerklicka på startmenyn och välja "Terminal (Admin)".

```
[Environment]::SetEnvironmentVariable("Path",[Environment]::GetEnvironmentVariable("Path", [EnvironmentVariableTarget]::User) + ";c:\mingw64\bin",[EnvironmentVariableTarget]::User)
```

</details>

<details>

<summary>Windows Path via System Properties</summary>

Vill man inte köra de långa koderna ovan så kan man göra samma sak lite mer manuellt.

* Gå till System Properties / Systeminställningar. Då kan nå dit genom att:
  * Söka efter system properties  eller systeminställningar
  * Gå till Settings / Inställningar -> System -> "Avancerade systeminställningar"
* Klicka på "Environment Variables"

<figure><img src=".gitbook/assets/image (47).png" alt=""><figcaption></figcaption></figure>

* Dubbelklicka på "Path" i övre delen av fönstret.
* Klicka på "New" / "Ny".
* Lägg in adressen till din installation.
  * **Winget:** `%localappdata%\Microsoft\WinGet\Packages\BrechtSanders.WinLibs.POSIX.MSVCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\mingw64\bin`
  * **Egen zip:** `c:\mingw64\bin`

</details>
