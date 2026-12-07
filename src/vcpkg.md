---
description: (Under bearbetning)
---

# Vcpkg

Vcpkg är en pakethanterare för C++, som underlättar installation av externa bibliotek.

## Installera vcpkg

Starta ett terminalfönster.

* Klona ner vcpkg-repot till c:
  * `git clone https://github.com/microsoft/vcpkg.git c:/vcpkg`
* Lägg till VCPKG\_ROOT till dina environment variables
  * `[System.Environment]::SetEnvironmentVariable('VCPKG-ROOT','c:\vcpkg', 'User')`
* Ställ in dina default-triplets så vcpkg vet vilken plattform du tänker kompilera till
  * `[System.Environment]::SetEnvironmentVariable('VCPKG_DEFAULT_TRIPLET','x64-mingw-dynamic', 'User')`
  * `[System.Environment]::SetEnvironmentVariable('VCPKG_DEFAULT_HOST_TRIPLET','x64-mingw-dynamic', 'User')`
* Lägg till c:\vcpkg till din environment-variabeln PATH
  * `[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\vcpkg", "User")`
* Låt vcpkg ladda ner senaste exe-filen
  * `C:\vcpkg\bootstrap-vcpkg.bat`

## Lägg till i projekt

I terminalen, kör:

```powershell
vcpkg new --application
```

Nu skapas två filer: `vcpkg.json` där installerade bibliotek listas, och `vcpkg-configuration.json` där inställingar för vcpkg samlas. Du behöver inte ändra något i någon av dem.

### CMakeTools

Skapa en `CMakeLists.txt` i projektet.

{% code title="CMakeLists.txt" lineNumbers="true" %}
```cmake
cmake_minimum_required(VERSION 3.10)

## Byt ut HelloWorld mot namnet på ditt projekt
project(HelloWorld)

## Byt ut projektnamnet & byt ut main.cpp mot namnet på din cpp-fil
add_executable(HelloWorld main.cpp) 
```
{% endcode %}

Skapa filerna CMakePresets.json och CMakeUserPresets.json. Den första innehåller inställningar som gäller för det här projektet oavsett dator; de andra innehåller inställningar som bara gäller på just den här datorn.

{% code title="CMakePresets.json" lineNumbers="true" expandable="true" %}
```cmake
{
  "version": 2,
  "configurePresets": [
    {
      "name": "vcpkg",
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build",
      "cacheVariables": {
        "CMAKE_TOOLCHAIN_FILE": "$env{VCPKG_ROOT}/scripts/buildsystems/vcpkg.cmake"
      }
    }
  ]
}
```
{% endcode %}

{% code title="CMakeUserPresets.json" lineNumbers="true" expandable="true" %}
```cmake
{
  "version": 2,
  "configurePresets": [
    {
      "name": "default",
      "inherits": "vcpkg",
      "cacheVariables": {
        "VCPKG_TARGET_TRIPLET": "x64-mingw-dynamic",
        "VCPKG_HOST_TRIPLET": "x64-mingw-dynamic",
        "CMAKE_BUILD_TYPE":"Debug"
      },
      "environment": {
        "VCPKG_ROOT": "c:/vcpkg/"
      }
    }
  ]
}
```
{% endcode %}

Kör kommandot "CMake: Configure" och välj GCC-versionen med högst versionsnummer om du har flera.

Starta om VS code; av någon anledning upptäcks inte alltid de nya json-filerna annars.

Välj "Default" som din configuration preset när du frågas om det.

## Lägga till ett bibliotek

* [Leta rätt på ett bibliotek](https://vcpkg.io/en/packages) att lägga till.
* I terminalen i vscode, skriv `vcpkg add` och namnet på biblioteket, t.ex:
  * `vcpkg add port sdl3`
* Skriv sedan `vcpkg` install och vänta tills den blir klar (kan ta en stund)

När den är klar så kommer vcpkg att visa vad du ska lägga till längst ner i din CMakeLists.txt. T.ex. kan det se ut såhär:

```
sdl3 provides CMake targets:

  find_package(SDL3 CONFIG REQUIRED)
  target_link_libraries(main PRIVATE SDL3::SDL3)
```

Då lägger du till de två sista raderna, så att din CMakeLists.txt ser ut ungefär så här:

{% code title="CMakeLists.txt" %}
```cmake
cmake_minimum_required(VERSION 3.10)
project(HelloWorld)

add_executable(HelloWorld main.cpp)

find_package(SDL3 CONFIG REQUIRED)
target_link_libraries(HelloWorld PRIVATE SDL3::SDL3)
```
{% endcode %}

{% hint style="danger" %}
**OBS:** Man byter alltså ut "main" mot namnet på sitt projekt!
{% endhint %}

## Felsökning

* Har du kört `vcpkg install`?
* Har du startat om Visual Studio Code?
* Har du använt "CMake: Select configuration preset" och valt default?
* Testa börja om – radera mapparna "build" och "vcpkg\_installed" och kör vcpkg install och cmake: build eller cmake: debug igen.
