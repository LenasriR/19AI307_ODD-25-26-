# Ex.No:3(E) INNER CLASS

## QUESTION:
Write a Java program to check if a number is an Armstrong number using Math.pow() and the Integer wrapper class. Take input from the user.

<img width="343" height="118" alt="image" src="https://github.com/user-attachments/assets/e32c5537-ded2-489f-9d52-4bff48bb283f" />

## AIM:
To write a Java program to check whether a given number is an Armstrong number using Math.pow() and the Integer wrapper class.

## ALGORITHM :
1. Start the program.
2. Read a number as input from the user using the Integer wrapper class.
3. Store the original number in a variable.
4. Count the number of digits in the number.
5. Extract each digit using the modulo operator.
6. Calculate the power of each digit using Math.pow() and add the results.
7. Compare the sum with the original number.
8. If both are equal, print that it is an Armstrong number; otherwise, print that it is not an Armstrong number.
9. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a InnerClass using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.*;
public class main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int num = sc.nextInt();
        int digits = Integer.valueOf(num).toString().length();
        int result = 0, digit, val = num;
        
        while(val > 0){
            digit = val % 10;
            result += Math.pow(digit, digits);
            val /= 10;
        }
        if(num == result)
            System.out.println(num + " is an Armstrong number.");
        else
            System.out.println(num + " is not an Armstrong number.");
    }
}
~~~
## OUTPUT:

<img width="871" height="355" alt="image" src="https://github.com/user-attachments/assets/b831ecfe-d20f-4d15-823e-f94fc22c2daf" />

## RESULT:
Thus, the Java program to check whether a number is an Armstrong number using Math.pow() and the Integer wrapper class was executed successfully.
