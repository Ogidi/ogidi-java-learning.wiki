File Name|Compile|.class file
---------|-------|-----------
Same.java|Yes|Same.class
Different.java|No|-
Same2|No|-
Diefferent|No|-

From this analysis, it clear that file containing java classes should have the same name as the java class.


# Valid Class Names <h1>
Class Name                         |Compilation|                 Reason
-----------------------------------|-----------|------------------------------------------
1. T                               |   Yes     |
2. cat                             |   Yes     |
3. 4G                              |   No      | Class and File names begins with a number
4. G4                              |   Yes     |
5. _Basket                         |   Yes     |
6. Play-Ground                     |   Yes     | 
7. *                               |   No      | It is not allowed to create files with name ' * '.
8. $Account                        |   Yes     |
9. Account$                        |   Yes     |
10. Test.Case                      |   No      | The dot (.) sign is not to be part of Class and File names
11. &Car                           |   No      | The ampersand (&) sign is used along with external or internal command and also operable or batch files.
12. Em@il                          |   No      | The at (@) sign is not allowed in File and Class names
13. #Set                           |   No      | The hash (#) sign is not allowed in File and Class names
14. North-West                     |   No      | The dash or minus (-) sign is not allowed in class and File names
15.                                |           |
16. Object                         |   Yes     |
17. if                             |   No      | "if" is a reserved or keyword in java
18. _                              |   Yes     | But a warning was given. WARNING: use of '_' as an identifier might not be supported in releases after Java SE 8.
19. W 20 W[T]                      |   No      | Invalid File and Class name.