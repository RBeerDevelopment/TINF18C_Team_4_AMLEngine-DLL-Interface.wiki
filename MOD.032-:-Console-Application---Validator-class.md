## Introduction
This module is part of [MOD.030 - Console Application](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Architecture#mod030-console-application). It contains the AML validation functionalities.

## Requirements
The following requirements are covered by this module:
* [/LF70/Validation](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Requirements#27-lf70Validation)

## Prerequisites
In order to use this module the following prerequisites should be met:
* The developer should have a working computer that can access the internet
* The developer should use Windows 10 as their operating system
* .NET Framework Version 4.7 (other versions could be used, but were not tested)

## Dependencies
This module depends on the AMLEngine module and on all of its dependencies. AMLEngine 2.1 was used during development.

## Communication with other modules/Interface  
In this project, this module is used as the Class that Validates a given AML Document. It only Communicates with the Console, the AML-Engine and other Standart C# Objects over its COM-Interfaces.

## Technical overview
### File Structure
This module includes just the Validator class File. Also a AML-File needs to exists somewhere on the Users connected Drives.
### Important Functions and Variables  
The most important function is the validate Function in the Validator.cs file. These are the current methods of the Validator Class:  
| Function name              | Description                        |
|----------------------------|------------------------------------|
| "Validator (Konstruktor)" |  This Funktion creates a new Validator Object, that can validate AML-Documents.|
| "validate" | This Functions validates and corrects the given AML-Document |

There's three parameters to give to this validate function:
| Parameter   | Prameter Description |
|-------------|-------------------------------------------------------------------------------------------------|
| doc | This contains the AML Document (wrapped in the CAEXDocument Class of the AML-Engine) that should be validated. |
| path | This contains the String of the Path of the Document that should be validated. |
| ref Options | This contains the reference to the Options Object, that defines, how the AML Document should be validated |