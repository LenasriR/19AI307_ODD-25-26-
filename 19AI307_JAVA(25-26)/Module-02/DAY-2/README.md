# Ex.No:2(B) METHODS

## QUESTION:
Write a method void modifyValue(int num) that tries to modify the passed value(add passed value with 10) and print "Inside method: "+num .
Show in main() that the original value does not change.
After calling modifyValue(int num) method in main , print the "Outside method: "+num

<img width="263" height="137" alt="image" src="https://github.com/user-attachments/assets/0791e1f1-5c60-4f51-89a5-fadc87637498" />

## AIM:

To write a Java program to demonstrate methods and understand that Java passes primitive values by value.

## ALGORITHM :

1. Start the program.
2. Create a class named prog.
3. Define a method modifyValue(int num).
4. Add 10 to num inside the method.
5. Print the modified value.
6. In the main() method, read an integer from the user.
7. Call modifyValue() by passing the integer.
8. Print the original value outside the method.
9. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Methods using Java
Developed by:Lenasri R 
RegisterNumber:212225040199  
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;

class prog {

    void modifyValue(int num) {
        num = num + 10;
        System.out.println("Inside method: " + num);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int num = scanner.nextInt();

        prog obj = new prog();
        obj.modifyValue(num);

        System.out.println("Outside method: " + num);

        scanner.close();
    }
}
~~~
## OUTPUT:

<img width="647" height="260" alt="image" src="https://github.com/user-attachments/assets/17b1fb77-132d-49a4-8762-630ef3a366a7" />

## RESULT:

Thus, the Java program to demonstrate pass-by-value using a method was successfully executed and the output was verified.
