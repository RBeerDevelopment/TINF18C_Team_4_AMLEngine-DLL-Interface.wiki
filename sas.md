## System Architecture Specification

###

### (

### Architekturspezifikation

### )



(TINF18C, SWE I Praxisprojekt 2018/2019)

Project:              AMLEngine-DLL Interfaces



Customer:          Rentschler &amp; Ewertz

                            Rotebühlplatz 41

                            70178 Stuttgart





Supplier:             Team 4 Joshua, Kevin, Krister, Lucas, Markus, Robin

                            Rotebühlplatz 41

                            70178 Stuttgart



| **Version** | **Date** | **Author** | **Comment** |
| --- | --- | --- | --- |
|

#
[ANNOTATION:

BY &#39;Robin Beer&#39;
ON &#39;2019-11-03T18:55:36&#39;
NOTE: &#39;Anpassen&#39;]
0.1
 | 21.10.2019 | Robin | Document created |
|

#
[ANNOTATION:

BY &#39;Robin Beer&#39;
ON &#39;2019-11-03T18:55:36&#39;
NOTE: &#39;Anpassen&#39;]
0.2
 | 25.10.2019 | Robin | Added Architectural Concept |
| 0.3 | 04.11.2019 | Robin | Finished Subsystem Specifications |





Table of Content

| **        2** |
| --- |
| **        2** |
|         2 |
|         2 |
|         3 |
| **        3** |
|         3 |
|         3 |
|         3 |
|         4 |
|         4 |
|         4 |
| **        5** |
| **        6** |
|         6 |
|         6 |
|         6 |
|         7 |
|         7 |
|         8 |
| **        8** |
|         8 |
|         8 |
|         8 |
|         8 |
|         9 |
|         9 |
|         9 |
|         9 |
|         9 |
|         9 |
|         9 |
|         9 |
|         10 |
|         10 |
|         10 |
|         10 |
|         10 |
|         **10** |

1.
###
### 1.
Introduction

The goal of this project is to develop software which facilitates the usage of the AMLEngine2.1 [1] in the programming languages C++ and JavaScript.

In the case of JavaScript to achieve this, the functionality shall be provided in the form of code, which can be used in other projects to interface with the AML.Engine.dll.

For C++ however, the wrapper is a collection of instructions and examples on how to use the AML.Engine.dll, not actual code with which other software interfaces.

The application also provides a console application tool, which validates and (de)compresses AMLX files.

1.
###
### 2.
System Overview

1.
  1. 1.System environment

The system is used in several environments. First it is used in software projects by developers to access the functionality of the AML.Engine.dll. On the other hand the project is run in an environment where a user wants to use the console application together with an AML file.

1.
  1. 2.Software environment

The C++ wrapper instructions shall explain how to use the AML.Engine.dll in C++ projects running on devices on which the .NET Framework version 4.7 or later is installed. It explains the usage with the Microsoft C++ Compiler and optionally also for the GNU C++ compiler.

The JavaScript wrapper shall allow the usage of the AML.Engine.dll in Node.js projects targeting Node.js version 12.x.x LTS on devices with access to .NET Framework version 4.7 or later.

The console application shall be usable on devices on which .NET Framework 4.7 or later is available.

Furthermore, both wrappers as well as the console application require the already imported Aml.Engine.dll in version 1.3.4 against which they have been developed. Newer versions may be supported but are not guaranteed to do so.

1.
  1. 3.Hardware Environment

The project runs on a common Client PC.

1.
###
### 3.
Architectural Concept

This project can be divided into three main parts: the C++ wrapper, the JavaScript wrapper and the console application.

The C++ wrapper is not a wrapper but another name for a list of instructions and examples on how to compile C++ code which uses the AML.Engine.dll. These instructions are available for the Microsoft C++ Compiler, GCC support is optional. They consist of a list of compiler settings. Usage examples will also be provided.

The JavaScript wrapper is source code which allows to use functionality from the AML.Engine.dll in the JavaScript runtime environment Node.js. Therefore it can invoke methods from the AML.Engine.dll. Additionally a small number of examples will be provided.

The console application includes a module for validating an AML file. This module uses functions included in the AMLEngine to analyze the file and issue an error message that contains the reason for the error and the line number on which the error occurred. The console application will also include another module to extract all the files contained in an AMLX file and compress the files back to an AMLX file.

1.
  1. 1.Quality Goals

The following bullet points describe the goals that should be achieved by the components of this project.

1.
  1.
    1. 1.1.Usability

In order to provide optimal usability, the goal is to create detailed documentation. This also includes the creation of example code with inline comments to demonstrate the usage of the wrappers.

1.
  1.
    1. 1.2.Maintainability

In order to provide optimal maintainability, the console application will be divided into different modules according to object oriented programming principles.

The JavaScript wrapper will also be separated into modules to make it easy to analyze and modify.

1.
  1.
    1. 1.3.Efficiency

Another focus in the project is, to keep it simple and efficient. Therefore, the goal is to introduce as little overhead as possible for the wrappers.

1.
  1.
    1. 1.4.Portability

The console application shall be usable without any additional files and not require any installation. Therefore, it will be fully portable. This point is not applicable to the wrappers.

1.
  1. 2.Architectural Model

The console application consists of three layers. The first one is the AML.Engine.dll itself. In this part, the business logic will be done. The second layer is the logic of the console application. This layer should manage the parameters and the function calls for the DLL. The last layer is the console interface. This is the layer that the user can directly access and from where he can control the application.

The JavaScript wrapper consists of three layers as well. The first one is the same as in the console application. The second one, is the wrapper itself. It forwards the calls of the functions in a valid style to the DLL and connects the node project with the DLL. The last one is the node-project. Here the developer can access the wrapper and use function calls to the wrapper to use the DLL and manage the AML file.

The C++ wrapper documentation has no architectural model, because it is only a documentation and not a software project.

1.
###
### 4.
System Design

***BILD***

Figure …: Component Diagram

1.
###
### 5.
Subsystem Specifications

  1. 1.\&lt;MOD.010\&gt;: C++ Wrapper

| **\&lt;MOD.010\&gt;** | C++ wrapper |
| --- | --- |
| **System requirements covered** | LF10, LF20 |
| **Service** | Supporting the developer to compile his code |
| **Interfaces** |
-
 |
| **External Data** |
- AML.Engine.dll
- AML File
 |
| **Storage Location** | Not applicable |
| **Open Points** |
- Possibility for compiling with gcc compiler
 |



1.
  1. 2.\&lt;MOD.020\&gt;: JS Wrapper

| **\&lt;MOD.020\&gt;** | JS wrapper |
| --- | --- |
| **System requirements covered** | LF30, LF40 |
| **Service** | Enabling the developer to use the functions of the AML.Engine.dll in his Node Project. |
| **Interfaces** | JavaScript functions which provides the same functionalities as the AMLEngine. |
| **External Data** |
- AML.Engine.dll
- AML file
- Edge module
 |
| **Storage Location** |  In a windows directory |
| **Open Points** |   |



1.
  1. 3.\&lt;MOD.030\&gt;: Console Application

| **\&lt;MOD.030\&gt;** | Console Application |
| --- | --- |
| **System requirements covered** | LF50, LF60, LF70 |
| **Service** | Loading of AML files and AMLX filesValidation and (un-)packing of AML /AMLX files |
| **Interfaces** | Windows Command Prompt |
| **External Data** |
- AML.Engine.dll
- AML file
- AMLX file
 |
| **Storage Location** | In a windows directory |
| **Open Points** |   |

1.
  1. 4.\&lt;MOD.031\&gt;: Console Application - Program class

| **\&lt;MOD.031\&gt;** | Console Application: Program class |
| --- | --- |
| **System requirements covered** | LF50 |
| **Service** | Loading of AML and AMLX files |
| **Interfaces** | Windows Command Prompt |
| **External Data** |
- AML.Engine.dll
- AML File
- AMLX file
 |
| **Storage Location** | Specified in \&lt;MOD.030\&gt; |
| **Open Points** |   |



1.
  1. 5.\&lt;MOD.032\&gt;: Console Application - Validator class

| **\&lt;MOD.032\&gt;** | Console Application - Validator class |
| --- | --- |
| **System requirements covered** | LF70 |
| **Service** | Validates AML files |
| **Interfaces** | C# function to validate CAEXDocuments and print error messages |
| **External Data** |
- CAEXDocuments stored in memory
 |
| **Storage Location** | Specified in \&lt;MOD.030\&gt; |
| **Open Points** |   |



1.
  1. 6.\&lt;MOD.033\&gt;: Console Application - (De-)Compressor

| **\&lt;MOD.033\&gt;** | Console Application - (De-)Compressor |
| --- | --- |
| **System requirements covered** | LF60 |
| **Service** | Enabling the user to compress, decompress, load and store AML files or AMLX files |
| **Interfaces** | C# function to compress or decompress files. |
| **External Data** |
- AML.Engine.dll
- AML files
- AMLX file
 |
| **Storage Location** | Specified in \&lt;MOD.030\&gt; |
| **Open Points** |   |

1.
###
### 6.
Technical Concepts

  1. 1.Persistence

Only applicable to the console application. Files shall be compressed and stored as an AMLX file in the location of the users choosing.

1.
  1. 2.User Interface

The user interface for the console application is specified in the \&lt;MOD-030\&gt;.

1.
  1. 3.Ergonomy

Not applicable for this project.

1.
  1. 4.Transaction Control

Not applicable for this project.

1.
  1. 5.Session Control

Not applicable for this project.

1.
  1. 6.Communication with other IT-Systems

For the wrappers the communication will be handled by the developer, who uses them.

The console application has no communication with other IT-Systems.

1.
  1. 7.Deployment

The wrappers will be imported by developers either through a copy of the code or through a packaging system.

The console application executable needs to be downloaded to the users device.

1.
  1. 8.Data Validation

The Data Validation is specified in the \&lt;MOD-032\&gt;.

1.
  1. 9.Exception Handling

For the JavaScript wrapper errors will be passed through to the developer and not handled by the wrapper itself.

The console application will throw exceptions when the file is invalid. Further specified in \&lt;MOD-030\&gt;.

1.
  1. 10.Logging

Not applicable for this project.

1.
  1. 11.Configurability

Not applicable for the wrappers.

Configurability will be handled through parameters in the console application.

1.
  1. 12.Parallelisation

Not applicable for this project.

1.
  1. 13.Internationalisation

All documentation, comments and the console application will be in English. Therefore it can be used widely.

1.
  1. 14.Migration

Not applicable for this project, because there is no old system of this project.

1.
  1. 15.Testability

The project will be tested with unit as well as user tests.

1.
  1. 16.Scalability

Not applicable for this project.

1.
  1. 17.Availability

Not applicable for this project.

1.
###
### 7.
Glossary

| .NET | The .NET Framework is a software development and runtime developed by Microsoft for Microsoft Windows. |
| --- | --- |
| AML | Automation Markup Language is an open standard data format for storing and exchanging plant planning data. |
| AMLX | Multiple files can be stored compressed in an AML-Container (.amlx). |
| C++ | C++ is an extension of theC programming language. |
| CAEX | Computer Aided Engineering Exchange |
| CLI | The Console Application Interface from Microsoft Windows. |
| DLL | Dynamic Link Library is a file format used to store precompiled code |
| GUI | Graphical User Interface |
| JS | JavaScript is a scripting language which supports dynamic typing. |
| Runtime environment | A runtime environment is an environment provided by the operating system for granting access to other system resources such as RAM. |

###