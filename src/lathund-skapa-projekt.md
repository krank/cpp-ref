# Lathund: Skapa projekt



* Starta Visual Studio Code
* **ENKELT PROJEKT**
  * Skapa en tom mapp och öppna den
  * Skapa en fil med ändelsen cpp, t.ex. "spel.cpp".
  * **Köra (Debugga) projektet**
    * Tryck F5
    * Välj den som börjar med "C/C++: g++ build and debug"
* **CMAKETOOLS + VCPKG**
  * Skapa ett enkelt projekt
  * I terminalen, kör `vcpkg new --application`
  * Skapa filerna CMakeLists.txt, CMakePresets.json och CMakeUserPresets.json.
    * Kopiera in innehållet i dem [härifrån](vcpkg.md#cmaketools).
  * I kommandopaletten, kör **Cmake: Configure**.
  * När du blir tillfrågad, välj **Default** som configuration.
  * **Köra (Debugga) projektet**
    * F1 → CMake: Debug
* **CMAKETOOLS UTAN VCPKG**
  * F1 → **CMake: Quick Start**
  * Ge projektet ett namn
  * Välj att det ska vara ett **C++**-projekt
  * Välj att det ska vara en **Executable**.
  * Kryssa inte i några "additional options"
  * Markera vilka av dina cpp-filer som ska ingå i projektet
  * Välj vilken CMake-preset som ska användas
    * Finns det ingen, välj "Add a new preset"
    * "Create from compilers"
    * Välj GCC
  * **Köra (Debugga) projektet**
    * F1 → CMake: Debug
* **CMAKETOOLS + VCPKG**
  * Skapa ett enkelt projekt
  * I terminalen, kör `vcpkg new --application`
  * Skapa filerna CMakeLists.txt, CMakePresets.json och CMakeUserPresets.json.
    * Kopiera in innehållet i dem [härifrån](vcpkg.md#cmaketools).
  * I kommandopaletten, kör **Cmake: Configure**.
  * När du blir tillfrågad, välj **Default** som configuration.
* **SKAPA GIT-REPOSITORY**
  * F1 → Add gitignore
    * Välj Visual Studio
  * Gå till Source Control
  * Initialize Repository
  * Skriv in ditt första commit-meddelande och stage:a alla filer du vill ha med (manuellt eller automatiskt)
  * Klicka på "Publish Branch".
  * Välj "Publish to GitHub **public** repository"
  * Om du behöver logga in eller göra något annat kommer VSCode att säga till. Följ instruktionerna.
