# Ex.No:3(F) WRAPPER CLASS

## QUESTION:
Write a Java program to convert a string to an integer using a wrapper class and perform addition.

<img width="188" height="147" alt="image" src="https://github.com/user-attachments/assets/f8435d36-d340-41f5-861c-62b2c4e49e0c" />

## AIM:
To write a Java program to convert string values into integer values using the Integer wrapper class and perform addition.

## ALGORITHM :
1. Import the Scanner class.
2. Create a Scanner object to get input from the user.
3. Read two numbers as strings.
4. Convert the strings into integers using Integer.valueOf().
5. Add the two integer values.
6. Display the sum.
7. Stop the program
## PROGRAM:
 ```
/*
Program to implement a Wrapper Class using Java
Developed by: Lenasri R 
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str1 = sc.nextLine();
        String str2 = sc.nextLine();

        Integer num1 = Integer.valueOf(str1);
        Integer num2 = Integer.valueOf(str2);

        int sum = num1 + num2;

        System.out.println("Sum = " + sum);
    }
}
~~~
## OUTPUT:

<img width="642" height="378" alt="image" src="https://github.com/user-attachments/assets/52661390-b6d9-4090-b6c1-5c25f1a2f14b" />

## RESULT:
Thus, the Java program to convert strings into integers using the Integer wrapper class and perform addition was successfully executed and the output was verified.

