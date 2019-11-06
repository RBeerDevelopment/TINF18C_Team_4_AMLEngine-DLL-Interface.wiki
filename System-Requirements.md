# Introduction

The goal of this project is to develop software which facilitates the usage of the AMLEngine[1] in the programming languages C++ and JavaScript.
In the case of JavaScript to achieve this, the functionality should be provided in the form of code, which can be used in other projects to interface with the AML.Engine.dll. For C++ however, the wrapper is a collection of instructions and examples on how to use the AMLEngine not the creation of code with which other software interfaces. 
The application also provides a console application tool, which validates AML files and (de)compresses AMLX files.


# Product Environment

The wrappers will be used in environments where users work with AML[2] files in programming languages other than C#. The source code aims to provide information on how the functionality can be used in JavaScript and C++. 
The JavaScript wrapper can be used in projects for the JavaScript runtime environment Node.js. Node.js is a JavaScript runtime which is used to build scalable applications in JavaScript [3].

Other parts of the software can be used to validate AML files with a console application. It is also possible to unpack or pack AMLX files. 

![](https://media.discordapp.net/attachments/638340518413205524/640637026974171136/Component_Diagram.png)