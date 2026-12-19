# Ex.No:2(D) VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:
Write a program to access a static variable using both class name and object.

<img width="595" height="165" alt="image" src="https://github.com/user-attachments/assets/5f76f634-e365-420a-ad2c-5f7bb6840559" />

## AIM:

To write a Java program to access a static variable using both the class name and an object.

## ALGORITHM :

1. Start the program.
2. Create a class and declare a static variable.
3. Create an object of the class.
4. Access the static variable using the class name.
5. Access the static variable using the object.
6. Display both values.
7. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Variable scope and Constructor using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
class prog{
    static int num;
    
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        num = sc.nextInt();
        prog obj = new prog();
        
        System.out.println("Accessing using class name: " +prog.num);
        System.out.println("Accessing using object: " +obj.num);
    }
}
~~~
## OUTPUT:

<img width="831" height="397" alt="image" src="https://github.com/user-attachments/assets/beaa16c9-9541-4f89-a9df-808720d49441" />

## RESULT:

Thus, the Java program to access a static variable using both the class name and an object was executed successfully.
