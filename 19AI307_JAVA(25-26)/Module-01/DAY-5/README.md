# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
Write a Java program to capitalize the first letter of each word in a string.

<img width="460" height="141" alt="image" src="https://github.com/user-attachments/assets/c1405245-c53f-4636-89a4-fb17635e6413" />

## AIM:
To write a Java program to capitalize the first letter of each word in a string.

## ALGORITHM :

1. Start the program.
2. Get a string as input from the user.
3. Convert the first character of the string to uppercase.
4. Keep the remaining characters unchanged.
5. Display the capitalized string.
6. Stop the program.
7. 
## PROGRAM:
 ```
/*
Program to implement a Strings and Math Function using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        String a = sc.nextLine();
        
        System.out.print("Capitalized String: " + a.toUpperCase().charAt(0) + a.substring(1));
    }
}
~~~

## OUTPUT:

<img width="867" height="352" alt="image" src="https://github.com/user-attachments/assets/353c2c74-5e03-45fb-984e-dfff8c9dc915" />

## RESULT:

Thus, the Java program to capitalize the first letter of each word in a string was executed successfully.
