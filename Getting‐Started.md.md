## Prerequisites
* .NET 8.0 SDK  
* MonoGame 3.8.1+ (Dev builds OK)  
* Windows, macOS or Linux (tested on Win 11 & Ubuntu 24.04)

## Build & Run
* git clone https://github.com/<you>/marys-game-engine.git
* cd marys-game-engine
* dotnet restore
* dotnet run --project MaryS.Editor

## First Launch
* The Desktop view appears.
* Click New Project → follow the mascot wizard.
* Hit Run (▶) to see the starter scene.
* Open Scene Editor, move an object, watch the change live.

## Folder Layout
* /Desktop    # Engine desktop shortcuts & docs
* /Modules    # Editor plugins (DLLs)
* /Games      # Each game lives here