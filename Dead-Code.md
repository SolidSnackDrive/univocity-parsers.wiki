# Dead Code
Dead code is a very common code smell in computer programming. It is the code that either always gets executed but whose results are never used in anywhere of the program, or the code that can never be reached. The execution of dead code wastes computation time and resource. Fortunately, fixing dead code is relatively easy. After confirming the "death" of a code, simply having it removed can fix the code smell. 

## Testing Code
The original unit tests for the fixed width parser take files and string as input formats. A set of different data with fixed width are passed into the parser as both files and strings. The input data cover the most common content that can appear in formatted data, like space padding, normal characters, special characters, and etc. Then, the output results are compared with the expected values in different aspects like content content, length, and etc. 
The original unit tests for the fixed width writer does similar things. They take different data inputs that cover the most common content that would appear in formatted data, and write the results into files. The results in the files are then compared to the expected value in multiple aspects. 

After carefully inspecting the original unit tests for the affected code components, I was able to conclude that the original unit tests had an appropriate code coverage. That is, if the original unit tests still pass after the refactoring, then the refactoring did not break the program. 

## Refactoring Plan
The content in class "FixedWidthFieldLengths" was potentially dead code. The class was deprecated by the original author, and its usage was entirely replaced by the "FixedWidthParserSetting" class. The class was not found to be used anywhere in the program. 

According to the document of the repository, the class used to be used in the fixed width parser and writer. The repository also contained unit tests for both the fixed width parser and writer. After evaluating the unit tests' code coverage, I had the following refactoring plan: 
1. Delete the class file using the safe delete tool offered by IntelliJ IDE. (Safe Delete automatically checks a file's usage before deleting it). 
2. Re-run the original unit tests for the fixed width parser and writer. 
3. If the unit tests pass, then the program is not broken by the refactoring. 

## Refactoring Process
![image](https://user-images.githubusercontent.com/31869286/159107560-e48a4d73-28ae-4821-a0c4-90449ba89b64.png)

The original unit tests for the fixed width parser and writer were run before any change was made to the program. 

<img width="1663" alt="Screen_Shot_2022-03-18_at_9 18 05_PM" src="https://user-images.githubusercontent.com/31869286/159107617-7c1ec976-4476-4a69-ad94-44723426011d.png">

Did a safe delete to the class file. According to the IDE output, the safe delete was successful and no usage of the class was found in the program. 

![image](https://user-images.githubusercontent.com/31869286/159107701-8068dae1-fcfb-4126-b2ca-78e849868248.png)

Re-run the unit tests, and all the tests passed. 

![image](https://user-images.githubusercontent.com/31869286/159107716-5bdd3a8c-d0d9-43fd-a766-7b1e34781b44.png)

The result of all unit tests before refactoring. 

![image](https://user-images.githubusercontent.com/31869286/159107726-b94a6e7e-b090-4528-ab61-b66e04684cee.png)

The result of all unit tests after refactoring. 

Hence the refactoring was successful. The code size got reduced. Also, deleting the irrelevant class potentially reduces the program's running time. 