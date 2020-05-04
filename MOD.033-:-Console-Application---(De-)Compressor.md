## Introduction
This module is part of [MOD.030 - Console Application](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Architecture#mod030-console-application). It contains the  (De-)Compressor functionalities.

## Requirements:
The following requirements are covered by this module:
* [/LF60/(De-)Compression](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Requirements#26-lf60de-compression)

## Prerequisites
In order to use this module the following prerequisites should be met:
* The developer should have a working computer that can access the internet
* The developer should use Windows 10 as their operating system
* .NET Framework Version 4.7 (other versions could be used, but were not tested)

## Dependencies
This module depends on the AMLEngine module and on all of its dependencies. AMLEngine 2.1 was used during development.

## Communication with other modules/Interface  
In this project, this module is used as the Class that Compresses or De-Compresses a given AML or AMLX Document. It only Communicates with the Console, the AML-Engine and other Standart C# Objects over its COM-Interfaces.

## Technical overview
### File Structure
This module includes just the DeCompressor class File. Also the Files that should be compressed/decompressed should exists on one of the users connected drives.
### Important Functions and Variables  
These are the current methods of the DeCompressor Class:  
| Function name              | Description                        |
|----------------------------|------------------------------------|
| "Compress" |  This Function creates a new AMLX File with its given Files. |
| "DeCompress" | This Functions decompresses an AMLX File. |

There's three parameters to give to the Compress Function:
| Parameter   | Prameter Description |
|-------------|-------------------------------------------------------------------------------------------------|
| sourceAMLFile| This contains the String of the Path to the AML Document that should be the new Main File in the new Archive. |
| file_target | This contains the String of the Path where the new AMLX File should be saved. |
| OtherFiles | This contains a List of all Paths to other Files that should be in the new Archive. |

There's two parameters to give to the DeCompress Function:
| Parameter   | Prameter Description |
|-------------|-------------------------------------------------------------------------------------------------|
| file_path_src | This contains the String of the Path of the AMLX-File that should be decompressed. |
| folder_path_target | This contains the String of the Path of the Folder, where the content of the AMLX-File should be extracted. |