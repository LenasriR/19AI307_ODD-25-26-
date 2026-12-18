# Ex.No:1(D) ARRAYS

## QUESTION:
Write a Java program to count the number of positive, negative, and zero elements in an array

<img width="417" height="291" alt="image" src="https://github.com/user-attachments/assets/16e3168c-2446-45d1-8955-8b5327f3ad25" />

## AIM:
To write a Java program to count the number of positive, negative, and zero elements in an array.

## ALGORITHM :

1. Start the program.
2. Get the size of the array as input.
3. Read the array elements from the user.
4. Initialize positive, negative, and zero counts to 0.
5. Use a for loop to check each array element.
6. If the element is greater than 0, increment positive count.
7. If the element is less than 0, increment negative count.
8. Otherwise, increment zero count.
9. Display the positive, negative, and zero counts.
10. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Array concept using Java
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
        int a[] = new int[n];
        int pos=0, neg=0, zero=0;
        
        for(int i=0; i<n; i++){
            a[i] = sc.nextInt();
        }
        for(int i=0; i<n; i++){
            if(a[i] > 0)
              pos++;
            else if(a[i] < 0)
              neg++;
            else 
              zero++;
        }
        System.out.println("Positive count: " +pos);
        System.out.println("Negative count: " +neg);
        System.out.println("Zero count: " +zero);
    }
}
~~~
## OUTPUT:

<img width="667" height="696" alt="image" src="https://github.com/user-attachments/assets/51cfa53d-7c5b-4d01-8df1-2ffb617f1b8a" />

## RESULT:

Thus, the Java program to count the positive, negative, and zero elements in an array was executed successfully.
