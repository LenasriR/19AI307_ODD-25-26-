# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:
The Fibonacci series is a sequence of numbers in which each number is the sum of the two preceding ones. The series starts with 0 and 1. Therefore, the beginning of the series looks like this:

0, 1, 1, 2, 3, 5, 8, 13, ...

<img width="456" height="182" alt="image" src="https://github.com/user-attachments/assets/787385f3-2572-4edb-96ec-ffc28b72013a" />

## AIM:
To write a Java program to generate and display the Fibonacci series using a for loop.

## ALGORITHM :

1. Start the program.
2. Get the number of terms as input from the user.
3. Initialize a = 0 and b = 1.
4. Print the Fibonacci Series.
5. Use a for loop to generate the series.
6. Print a and calculate the next term using c = a + b.
7. Update a = b and b = c.
8. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Looping Statement using Java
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
        int n = sc.nextInt();
        int a=0, b=1, c;
        
        System.out.print("Fibonacci Series: 0 1 ");
        for(int i=2; i<n; i++){
            
            c = a+b;
            System.out.print(c + " "); 
            a = b;
            b = c;
        }
    }
}
~~~
## OUTPUT:

<img width="932" height="335" alt="image" src="https://github.com/user-attachments/assets/3d6e4172-dfe8-4d92-b86b-b33f91cf0432" />

## RESULT:

Thus, the Java program to generate the Fibonacci series using a for loop was executed successfully.
