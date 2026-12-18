# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
Aliens scan DNA numbers:
If the DNA number is divisible by 2 and ends in 4, they accept it.
If the DNA number is divisible by 2 but ends in anything else, it’s a suspect.
If the DNA is odd, they reject it.
<img width="388" height="180" alt="image" src="https://github.com/user-attachments/assets/c924703e-23b8-4f98-9518-799d1cff6dc1" />

## AIM:
To write a Java program to classify a DNA number as Accepted, Suspect, or Rejected based on its divisibility by 2 and its last digit.

## ALGORITHM :
1. Start the program.
2. Get the DNA number as input.
3. If the number is odd, print Rejected.
4. If the number is divisible by 2 and its last digit is 4, print Accepted.
5. Otherwise, print Suspect.
6. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a conditional statement using Java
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
        int a = sc.nextInt();
        
        if(a%10 == 4){
            System.out.println("Accepted");
        }else if(a%2 != 0){
            System.out.println("Rejected");
        }else{
            System.out.println("Suspect");
        }
        sc.close();
    }
}
~~~
## OUTPUT:

<img width="857" height="341" alt="image" src="https://github.com/user-attachments/assets/6276e7c8-0241-453b-904d-24fea18e3315" />

## RESULT:

Thus, the Java program was executed successfully and the DNA number was classified as Accepted, Suspect, or Rejected based on the given conditions.
