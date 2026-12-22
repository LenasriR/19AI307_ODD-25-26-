# Ex.No:5(D) THREAD PRIORITY

## QUESTION:
Write a java program for determine the priority and name of the current thread.
Note : Read the threadname from the User

<img width="365" height="185" alt="image" src="https://github.com/user-attachments/assets/57ee2185-0d84-4a4b-9345-4c7f43b8bb6a" />

## AIM:
To write a Java program to determine the name and priority of the current thread by reading the thread name from the user.

## ALGORITHM :
1. Start the program.
2. Create a Scanner object to read the thread name from the user.
3. Create a Thread object.
4. Set the user-entered name to the thread.
5. Get and display the thread name.
6. Get and display the thread priority.
7. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Thread Priority Concept using Java
Developed by: Lenasri R
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
import java.lang.*;
public class main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        String tName = sc.next();
        Thread t = new Thread();
        t.setName(tName);
        System.out.println("Priority of Thread: " +t.getPriority());
        System.out.println("Name of Thread: " +t.getName());
        System.out.println(t);
    }
}
~~~
## OUTPUT:

<img width="798" height="295" alt="image" src="https://github.com/user-attachments/assets/d89152e9-9682-402f-a9dd-5a38128b780e" />

## RESULT:
Thus, the Java program to determine the name and priority of the current thread was executed successfully.
