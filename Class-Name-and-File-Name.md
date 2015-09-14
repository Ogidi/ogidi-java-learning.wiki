File Name|Compile|.class file
---------|-------|-----------
Same.java|Yes|Same.class
Different.java|No|-
Same2|No|-
Diefferent|No|-

From this analysis, it clear that file containing java classes should have the same name as the java class.


               Valid Class Names
               -----------------
Class Name           |Compilation|                 Reason
---------------------|-----------|------------------------------------------
1. T                 |   Yes     |
2. cat               |   Yes     |
3. 4G                |   No      | Class and File names begins with a number
4. _Basket           |   Yes     |
5. Play-Ground       |   No      | The dash or minus (-) sign is not allowed in class and File names
6. *                 |   No      | It is not allowed to create files with name ' * '.
7. $Account          |   Yes     |
8. Account$          |   Yes     |
9. Test.Case         |   No      | The dot (.) sign is not to be part of Class and File names
10. &Car             |   No      | The ampersand (&) sign is used along with external or internal command and also operable or batch files.
11. Em@il            |   No      | The at (@) sign is not allowed in File and Class names
12. #Set             |   No      | The hash (#) sign is not allowed in File and Class names
13. North-West       |           |
14.                  |           |
15. Object           |           |
16. if               |           |
17. _                |           |
18. W 20 W[T]        |           |