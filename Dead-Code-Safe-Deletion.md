# Safe Delete Unused Declarations


## Testing Code

## Refactoring
![image](https://user-images.githubusercontent.com/31869286/159094626-bd3d96a0-e1cd-44e9-aa9c-521a2a6174c4.png)
The IntelliJ IDE shows 736 warnings of unused declaration in the code inspection tool. Fortunately, the IDE provides a refactoring tool called Safe Delete, which allows us to safely remove files and symbols from the source code by automatically searching for usage and dependency before deleting them. Any file or symbol that has an actual usage would not be deleted unless necessary adjustments are made. 
![image](https://user-images.githubusercontent.com/31869286/159095252-6bf4cb29-fe74-4bb6-8854-a8ed74159e7f.png)
Select the "quick fixes to all the problems" to start the safe delete. Check the "Search in comments and strings" and "Search for text occurrences" options. 
![image](https://user-images.githubusercontent.com/31869286/159095667-3ce09e1d-725d-462a-aaad-db710d04b61e.png)
