# Safe Delete Unused Declarations


## Testing Code

## Refactoring
![image](https://user-images.githubusercontent.com/31869286/159094626-bd3d96a0-e1cd-44e9-aa9c-521a2a6174c4.png)

The IntelliJ IDE shows 736 warnings of unused declaration in the code inspection tool. Fortunately, the IDE provides a refactoring tool called Safe Delete, which allows us to safely remove files and symbols from the source code by automatically searching for usage and dependency before deleting them. Any file or symbol that has an actual usage would not be deleted unless necessary adjustments are made. 
Here, I will only perform the Safe Delete on 

![image](https://user-images.githubusercontent.com/31869286/159095252-6bf4cb29-fe74-4bb6-8854-a8ed74159e7f.png)

Select the "quick fixes to all the problems" to start the safe delete. Check the "Search in comments and strings" and "Search for text occurrences" options. 

![image](https://user-images.githubusercontent.com/31869286/159095667-3ce09e1d-725d-462a-aaad-db710d04b61e.png)

The Safe Delete feature shows a list of files that have usages and could not be safely deleted. 

![image](https://user-images.githubusercontent.com/31869286/159096203-e43c6a13-c494-4391-9ff1-75bb784a4e7a.png)

Also, the Safe Delete feature has shown 2085 occurrences found in comments, strings and non-code files. Lots of these occurrences do not actually mean the files are unsafe to delete, for example, there is a terribly named class called "A" in one of the test methods, so any comment that contains an "A" will prevent the class from being safely deleted, despite the fact that the class may or may not have an actual usage. I chose not to bother looking into these files, since distinguishing them required a much more comprehensive understanding of the repository. 

![image](https://user-images.githubusercontent.com/31869286/159096875-7e2c3e23-33b0-40b5-b3e2-ed67e42bf942.png)




