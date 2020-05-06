# 1. Scope
The TCS / TRP (Test Case Specification / Test Report) describes the environment, the
preconditions and the actions of a test performed or to be performed. If the test was performed, the results are given. Test Case Specification / Test Reports are referenced by System Integration Plans/Reports (SIP/SIR), by System Test Plans/Reports (STP/STR) and by System Validation Plans/Reports (SVP/SVR).

# 2. Definitions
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
|:--|:--:|:--|:--|
|1|Version 1.0|C++ Wrapper|Compiler settings to allow the usage of the AMLEngine.dll in a C++ project|
|2|Build 1.0|AML Console Application|CLI for Validating and (De-)Compressing of AML Files|
|3|1.0.5|Javascript Wrapper|Wrapper for AmlEngine.dll in Node JS|

# 4. Test equipment
The needed test equipment for all the tests are specified in the testing setup in the STP.  

# 5. Appendix: Test Cases

## 5.1 Testsuite <TS-001 C++ Wrapper>
### 5.1.1. <TC-001-001> (Follow Wrapper instructions)
|Term|Value|
|:--|:--|
|Testcase ID:|TC-001-001|
|Testcase Name:|C++ Wrapper|
|Req.-ID:|UC.001, /LF10/C++ Functions, /LF20/C++ usability|
|Description:|This test case verifies that the C++ wrapper instructions are understandable and lead to a correct executable, which uses the AMLEngine.DLL. |

### Test Steps
|Step|Action|Expected Result|Actual Result|
|:--|:--|:--|:--|
|1|Install Visual Studio Community or Enterprise Microsoft. |The editor can be started.|Editor could be opened.|
|2|Download the wrapper instructions from the official github repository of this project or open it in the browser|The wrapper documentation can be opened to read.|The wrapper could be opened.|
|3|Follow the wrapper instructions|A code example using the AMLEngine.dll is ready to compile.|The code example could be created.|
|4|Compile the code with help of the wrapper instructions.|An executable is built by the compiler tools.|The Code example was successfully compiled.|
|5|Run the executable.|The executable runs.|The executable was successfully started and ran.|  
<br/><br/>
|__Test result__|
|Tester:|Krister, Kevin, Markus|
|Date:|01.05.2020|
|Testcase result:|PASS|


## 5.2 Testsuite <TS-002 JS Wrapper>
### 5.2.1. <TC-002-001> Wrapper import
|Term|Value|
|:--|:--|
|Testcase ID:|TC-002-001|
|Testcase Name:|Wrapper import|
|Req.-ID:|UC.002, LF30, LF40|
|Description:|Validates that the wrapper package can be downloaded and imported into a node project.|Hint: Not testable yet, since the package has not been uploaded to NPM yet.|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Make sure to have all the required software installed. (See 7.3)|n/a|
|2|Run the command ``npm i amlenginewrapper --save``|Success message is displayed and the package is added to the package.json file|
|3|Invoke the interactive node terminal using the command ``node``|The console displays the message "Welcome to Node.js"|
|4|Write the command ``wrapper=require('amlenginewrapper');``|The package is imported without any error messages|
<br/><br/>
|__Test result__|
|Tester:|Joshua|
|Date:|01.05.2020|
|Testcase result:|PASS|
### 5.2.2. <TC-002-002> Valid call and invalid call handling
|Term|Value|
|:--|:--|
|Testcase ID:|TC-002-002|
|Testcase Name:|Valid call and invalid call handling|
|Req.-ID:|UC.002, LF30, LF40|
|Description:|Validates that the wrapper package can access all supported functions inside the Adapter. Validates that the wrapper package can also handle invalid function calls.|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Make sure to have all the required software installed. (See 7.3)|n/a|
|2|Run the command ``npm i amlenginewrapper --save``|Success message is displayed and the package is added to the package.json file|
|3|Invoke the interactive node terminal using the command ``node``|The console displays the message "Welcome to Node.js"|
|4|Write the command ``wrapper=require('amlenginewrapper');``|The package is imported without any error messages| 
|5|Enter the test data specified in the System Test Plan.|The output matches the expected result.|
<br/><br/>
|__Test result__|
|Tester:|Joshua|
|Date:|01.05.2020|
|Testcase result:|PASS|

### 5.2.3. <TC-002-003> Supported functions
|Term|Value|
|:--|:--|
|Testcase ID:|TC-002-003|
|Testcase Name:|Supported functions|
|Req.-ID:|UC.002, LF30, LF40|
|Description:|Validates that all supported functions can be called using their quick access option|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Make sure to have all the required software installed. (See 7.3)|n/a|
|2|Run the command ``npm install AMLEngineDLLWrapper --save``|Success message is displayed and the package is added to the package.json file|
|3|Invoke the interactive node terminal using the command ``node``|The console displays the message "Welcome to Node.js"|
|4|Write the command ``wrapper=require('amlenginewrapper');``|The package is imported without any error messages|
|5|Enter the test data specified below using the following syntax:<br> ``wrapper.<function>(<parameters>);``|The output matches the expected result.|
<br/><br/>
|__Test result__|
|Tester:|Joshua|
|Date:|01.05.2020|
|Testcase result:|PASS|


## Testsuite <TS-003 Console Application>
### 5.3.1. <TC-003-001> UI-Test
|Term|Value|
|:--|:--|
|Testcase ID:|TC-003-001|
|Testcase Name:|UI-Test|
|Req.-ID:|(Usability)|
|Description:|This Test Case verifies the Usability of the Console-Application|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Download and start the Console Application in Windows 10|A Console Application should start and the Main Menu should appear|
|2|Check if the Main Menu is written correctly and that the UI is user friendly and understandable.|It should be user friendly, understandable and correct.|
|3|Check if the Options Menu is written correctly and that the UI is user friendly and understandable.|It should be user friendly, understandable and correct.|
|4|Check if the Validation Menu is written correctly and that the UI is user friendly and understandable. For this a File from Example Files should be verified.|It should be user friendly, understandable and correct.|  
|5|Check if the DeCompress Menu is written correctly and that the UI is user friendly and understandable. For this a AMLX File from Example Files should be used.|It should be user friendly, understandable and correct.|
|6|Check if the Compress Menu is written correctly and that the UI is user friendly and understandable. For this the Files from Step 5 should be Compressed.|It should be user friendly, understandable and correct.|
|7|Repeat Steps 1-6 in Windows 7 if possible.|It should work the same as with Windows 10|
<br/><br/>
|__Test result__|
|Tester:|Markus|
|Date:|01.05.2020|
|Testcase result:|PASS|


### 5.3.2. <TC-003-002> Validation Test
|Term|Value|
|:--|:--|
|Testcase ID:|TC-003-002|
|Testcase Name:|Validation Test|
|Req.-ID:|LF70|
|Description:|This Test verifies the Validation Functionality of the Console Application |

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Do Step 2 and 3 with all Combinations of the Options (both off, one of the other on etc.)||
|2|Validate a correct File using the Validation Menu.|It should validate correctly.|
|3|Validate an incorrect File using the Validation Menu. Try both Options, if possible, of Repair the Error and Override the old File. (Depending on the set Option from the Menu)|It should show an error and the option to Repair it. (Depending on the set Options from the Menu)|
<br/><br/>
|__Test result__|
|Tester:|Markus|
|Date:|01.05.2020|
|Testcase result:|PASS|


### 5.3.3. <TC-003-003> (De-)Compression Test
|Term|Value|
|:--|:--|
|Testcase ID:|TC-003-003|
|Testcase Name:|(De-)Compression Test|
|Req.-ID:|LF60|
|Description:|This Test verifies the Compress and Decompress Functionality of the Console Application.|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|Go to the Decompress Menu and Decompress an AMLX File (you can use the File in Example Files but you don't have to).|The File should be Decompressed successfully.|
|2|Go to the Compress Menu and Compress one File. (You can use the Files from the DeCompression if you want to, but you don't have to)|The File should be Compressed successfully.|
|3|Go to the Compress Menu and Compress two or more Files, but don't use a ClassModel. (You can use the Files from the DeCompression if you want to, but you don't have to)|The Files should be Compressed successfully.|
|4|Go to the Compress Menu and Compress two or more Files and use a ClassModel. (You can use the Files from the DeCompression if you want to, but you don't have to)|The Files should be Compressed successfully.|
<br/><br/>
|__Test result__|
|Tester:|Markus|
|Date:|01.05.2020|
|Testcase result:|PASS|


### 5.3.4. <TC-003-004> Import Test
|Term|Value|
|:--|:--|
|Testcase ID:|TC-003-004|
|Testcase Name:|Import Test|
|Req.-ID:|LF50|
|Description:|This Test verifies the Import Functionality per Startparameter of the Console Application.|

### Test Steps
|Step|Action|Expected Result|
|:--|:--|:--|
|1|The Console Application has the following Parameters:<br> - path and a valid path after that<br> - validate -> declares that the File should be validated<br> - compress -> declares that the File should be compressed This can look like this: ``ConsoleApplication.exe --path C:\File.aml -- validate`` The First Test Step is that you should Test the Functionality with a valid path and every combination (no parameters, all parameters etc.)|The Console Application should give correct Errors and work correctly.|
|2|Test the Functionality with an invalid path and every combination of parameters|The Console Application should give correct Errors.|
<br/><br/>
|__Test result__|
|Tester:|Markus|
|Date:|01.05.2020|
|Testcase result:|PASS|
