## Communication with other modules/Interface  
In this project, this module is used as the Main Class. It only Communicates with the Console and other Standart C# Objects over its COM-Interfaces.

## Technical overview
### File Structure
This module includes just the Program class File. Other Files can be Used to interact with the Program but they dont have to.
### Important Functions and Variables  
The most important function is the Main function in the Program.cs file. These are the current methods to invoke:  
| Function name              | Description                        |
|----------------------------|------------------------------------|
| "main" |  This Function starts the Functionality of the Commandline Application.|

There's two parameters to give to this Invoke function:
| Parameter   | Prameter Description |
|-------------|-------------------------------------------------------------------------------------------------|
| args | This contains the Start Parameters to pre configure the Functionality of the Console Application. |