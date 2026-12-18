# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:
Lovely wants to enter a secure tech conference. The security system checks certain conditions to grant access. These conditions are:
She must be registered (true/false).
She must have a valid ID (true/false).
She must NOT be blacklisted (true/false).

<img width="345" height="185" alt="image" src="https://github.com/user-attachments/assets/83e81ad3-56c5-4685-b829-874d122e1929" />

## AIM:
To write a program using logical operators (AND && and NOT !) to check whether Lovely is eligible to enter the secure tech conference and print whether access is granted or denied.

## ALGORITHM :

1. Start the program.
2. Read three boolean values: isRegistered, hasValidID, and isBlacklisted.
3. Check whether she is registered AND has a valid ID AND NOT blacklisted.
4. If all conditions are true, print Access Granted: true.
5. Otherwise, print Access Granted: false.
6. Stop the program.

## PROGRAM:
 ```
/*
Program to implement variables and Operators using Java
Developed by: Lenasri R
RegisterNumber:  212225040199
*/
```

## Sourcecode.java:
~~~
import java.util.Scanner;
class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        boolean a = sc.nextBoolean();
        boolean b = sc.nextBoolean();
        boolean c = sc.nextBoolean();
        
        boolean result = a && b && !c;
        System.out.println("Access Granted: " +result);
        sc.close();
    }
}
~~~
## OUTPUT:

<img width="648" height="382" alt="image" src="https://github.com/user-attachments/assets/44c29bf5-3a25-4d4f-98b9-9e987d247943" />

## RESULT:

Thus, the program successfully evaluates the given conditions using logical operators and displays whether access is granted or denied.
