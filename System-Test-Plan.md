## Table of content -> maybe not
# 1. Scope
The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given.

# 2. Glossary
|Abbreviation|Description|
|:--:|:--:|
|TC|Testcase|
|CLI|Command User Interface|
|AML|AutomationML|
|AMLX|AutomationMLContainer|
|DLL|Dynamic Linked Library|

# 3. Product names and attributes
The following test objects must be verified:
|Ref.-Id.|Product Number|Product Name|Product Description|
|:--|:--:|:--:|:--|
|1|Version 1.0|C++ Wrapper|Compiler settings to allow the usage of the AMLEngine.dll in a C++ project|
|2|Build 1.0|AML Console Application|CLI for Validating and (De-)Compressing of AML Files|
|3|Build 1.0|Javascript Wrapper|Wrapper for AmlEngine.dll in Node JS|

# 4. Features
|Req. - ID|Functionality|Prio|Testsuite ID|
|:--|:--:|:--|:--|
|LF10|C++ Functions|C|TS-001|
|LF20|C++ usability|C|TS-001|
|LF30|Javascript Functions|A|TS-002|
|LF40|Javascript Usability|A|TS-002|
|LF50|Import|A|TS-003|
|LF60|(De-)Compression|B|TS-004|
|LF70|Validation|B|TS-005|

# 5. Test preparation strategy
The test Schematics is based on the project structure. A test suite for each individual use-case is created. They each contain several tests. In this project there are main test suits for the JS Wrapper, C++ Wrapper and the Console Application. 

The JS Wrapper has to provide the AML functions. Each function has to validate the user input. Also there has to be checked whether all data needed is delivered. 

The C++ Wrapper has to enable the developer to use the Amlengine.dll in his project. It has to be tested for full functionality and usability.

# 6. Test execution strategy
Since this is a Test for a new Software Product, a full test is required. The test should be divided in the following phases:
## 6.1 Javascript Wrapper
## 6.2 Console Application
## 6.3 C++ Wrapper

Since the Javascript Wrapper is the least tested Product (13.04.2020), it will be the first to be tested.
After that the Console Application shall be tested, as it is the second most complex Product of the Project.
In the last step, the C++ Wrapper shall be tested.

# 7. Testing setup
# 7.1 Console Application
The only Test equipment required is a fully functional Version of the Product.

# 7.2 C++ Wrapper
The only Test equipment required is a fully functional Version of the Product.

# 7.3 JS Wrapper
To test this module the following software is required:
- Node.js version 12.14.1 or higher
- NPM version 6.13.7 or higher

All test cases can be tested using only the command line. Alternatively all commands can also be written to a file and executed using the following command:
 ```javascript
node <filename>.js
```

# 8. Test schedule and budget
|Testsuite|Begin|End|
|:--|:--|:--|
|C++ Wrapper|13.04.2020|08.05.2020|
|JS Wrapper|13.04.2020|08.05.2020|
|Console Application|13.04.2020|08.05.2020|

No budget is required for testing.

# 9. Test planning
|Testsuite|Test objective|Testplan creator|Testplan Reviewer|Tester|
|:--|:--:|:--:|:--:|:--:|
|TS-001|C++ Wrapper|Lucas Krauter|Krister Wolfhard|Kevin Kretschmar|
|TS-002|JS Wrapper|Markus Limbacher|Krister Wolfhard|Joshua Franz|
|TS-003|Console Application|Joshua Franz|Krister Wolfhard|Markus Limbacher|

# 10. References/Standards
[1] [SRS TINF18C AMLEngine-DLL Interfaces](https://github.com/RBeerDevelopment/TINF18C_Team_4_AMLEngine-DLL-Interface/wiki/System-Requirements)

# 11. Appendix: Test Cases
## 11.1 Testsuite <TS-001 C++ Wrapper>
# 11.1.1. <TC-001-001> (Follow Wrapper instructions)
|Term|Value|
|:--|:--|
|Testcase ID:|TC-001-001|
|Testcase Name:|C++ Wrapper|
|Req.-ID:|UC.001, /LF10/C++ Functions, /LF20/C++ usability|
|Description:|This test case verifies that the C++ wrapper instructions are understandable and lead to a correct executable, which uses the AMLEngine.DLL. |

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Install Visual Studio Community or Enterprise Microsoft. |The editor can be started.|
|2|Download the wrapper instructions from the official github repository of this project or open it in the browser|The wrapper documentation can be opened to read.|
|3|Follow the wrapper instructions|A code example using the AMLEngine.dll is ready to 
compile.|
|4|Compile the code with help of the wrapper instructions.|An executable is built by the compiler tools.|
|5|Run the executable.|The executable runs.|

### Testdata: TC-001-001
|Dataset Nr|Instructions Understandable|Instructions lead to a full correct executable|
|:--|:--|:--|
|1|Yes|Yes|
|2|Yes||No? Instruction was to open the documentation and read its contents|
|3|In 2_download_aml_engine.md Step 4: After clicking "Add reference..." No "Browse" clickable|No|
|4|Couldnâ€™t be done without previous step|No|
|5|Couldnâ€™t be done without previous step|No|