# Ex.No:4(A) EXCEPTION HANDLING

## QUESTION:
Write a program that reads two integers and divides the first by the second. Handle the case when division by zero occurs.

## AIM:
To write a Java program to divide two integers and handle the ArithmeticException when division by zero occurs using exception handling.

## ALGORITHM :
1. Start the program.
2. Read two integers from the user.
3. Divide the first integer by the second.
4. Use a try block to perform the division.
5. Use a catch block to handle ArithmeticException if the second number is zero.
6. Display the result or an appropriate error message.
7. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Exception Handling using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int a = sc.nextInt();
        int b = sc.nextInt();
        try{
            System.out.println("Result: " +(a/b));
        }
        catch(Exception e){
            System.out.println("Error: Division by zero");
        }
        sc.close();
    }
}
~~~
## OUTPUT:

<img width="776" height="407" alt="image" src="https://github.com/user-attachments/assets/c3ffcf15-1f95-47ff-968c-e17ba698ced9" />

## RESULT:
Thus, the Java program to divide two integers and handle division by zero using exception handling was executed successfully.
