# Raylib setup

Om du använder [vcpkg ](../../vcpkg.md)är det ganska lätt.

* Skapa ett nytt projekt med en main.cpp och [övrig setup för vcpkg](../../vcpkg.md#lagg-till-i-projekt).
* Kör `vcpkg add port raylib` och `vcpkg install`.
* Redigera CMakeLists.txt så den innehåller `find_package` och `target_link_libraries` för Raylib.

```
cmake_minimum_required(VERSION 3.10)
project(HelloWorld)

add_executable(HelloWorld main.cpp)

find_package(raylib CONFIG REQUIRED)
target_link_libraries(HelloWorld PRIVATE raylib)
```

<details>

<summary>Utan Vcpkg</summary>

Skapa ett nytt CmakeTools-projekt.

Skapa en undermapp som heter "sources" och flytta in din cpp-fil dit.

Skapa också en undermapp som heter "assets". Här kommer du lägga bilder, ljudfiler osv som du vill använda.

Redigera din CMakeLists.txt så att den ser ut så här:

{% code lineNumbers="true" fullWidth="true" %}
```cmake
cmake_minimum_required(VERSION 3.10.0)
project(ditt_projektnamn VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Adding Raylib
include(FetchContent)
set(FETCHCONTENT_QUIET FALSE)
set(BUILD_EXAMPLES OFF CACHE BOOL "" FORCE) # don't build the supplied examples
set(BUILD_GAMES    OFF CACHE BOOL "" FORCE) # don't build the supplied example games

FetchContent_Declare(
    raylib
    GIT_REPOSITORY "https://github.com/raysan5/raylib.git"
    GIT_TAG "master"
    GIT_PROGRESS TRUE
)

FetchContent_MakeAvailable(raylib)

# Adding our source files
file(GLOB_RECURSE PROJECT_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_LIST_DIR}/sources/*.cpp") # Define PROJECT_SOURCES as a list of all source files
set(PROJECT_INCLUDE "${CMAKE_CURRENT_LIST_DIR}/sources/") # Define PROJECT_INCLUDE to be the path to the include directory of the project

# Declaring our executable
add_executable(${PROJECT_NAME})
target_sources(${PROJECT_NAME} PRIVATE ${PROJECT_SOURCES})
target_include_directories(${PROJECT_NAME} PRIVATE ${PROJECT_INCLUDE})
target_link_libraries(${PROJECT_NAME} PRIVATE raylib)

# Setting ASSETS_PATH
target_compile_definitions(${PROJECT_NAME} PUBLIC ASSETS_PATH="${CMAKE_CURRENT_SOURCE_DIR}/assets/") # Set the asset path macro to the absolute path on the dev machine
#target_compile_definitions(${PROJECT_NAME} PUBLIC ASSETS_PATH="./assets") # Set the asset path macro in release mode to a relative path that assumes the assets folder is in the same directory as the game executable
```
{% endcode %}

Om allt fungerar nu, och du har tillägget CMake Tools installerat, så bör nu senaste versionen av RayLib laddas ner och bli automatiskt tillgänglig i ditt projekt, och när du kör **CMake Debug** via kommandopaletten så bör Raylib kompileras tillsammans med och kunna inkluderas i ditt projekt.

</details>

### Inkludera Raylib <a href="#h.p_juwpvkt-mpln" id="h.p_juwpvkt-mpln"></a>

{% hint style="warning" %}
**OBSERVERA:** För att du ska kunna använda Raylib så måste du skriva in följande bland dina include-rader högst upp i programfilen:

```csharp
#include "raylib.h"
```
{% endhint %}
