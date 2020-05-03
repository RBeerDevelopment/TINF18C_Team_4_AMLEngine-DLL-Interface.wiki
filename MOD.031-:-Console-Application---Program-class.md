## Introduction
This module is part of [MOD.030 - Console Application](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Architecture#mod030-console-application). It contains the Main Console functionalities.

## Prerequisites
In order to use this module the following prerequisites should be met:
* The developer should have a working computer that can access the internet
* The developer should use Windows 10 as their operating system
* .NET Framework Version 4.7 (other versions could be used, but were not tested)

## Dependencies
This module depends on the AMLEngine module and on all of its dependencies. AMLEngine 2.1 was used during development.

## Communication with other modules/Interface  
In this project, this module is used as the Main Class. It Communicates with the Console and other Standart C# Objects over its COM-Interfaces. Also it Communicates with the Validation and (De-)Compression Object over their public Functions.

## Technical overview
### File Structure
This module includes just the Program class File. Other Files can be Used to interact with the Program but they dont have to.
### Important Functions and Variables  
The most important function is the Main function in the Program.cs file. These are the current methods to invoke:  
| Function name              | Description                        |
|----------------------------|------------------------------------|
| "main" |  This Function starts the Functionality of the Commandline Application.|

There's one parameters to give to this Main function:
| Parameter   | Prameter Description |
|-------------|-------------------------------------------------------------------------------------------------|
| args | This contains the Start Parameters to pre-configure the Functionality of the Console Application. |