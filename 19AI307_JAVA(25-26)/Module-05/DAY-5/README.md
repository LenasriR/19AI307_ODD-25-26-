# Ex.No:5(E) MULTITHREADING -SYNCHRONIZATION

## QUESTION:
Create a program that reads a thread name and a priority (1–10), sets that priority to a new thread, prints both values.

 Input:
Two lines: <threadName>, <priority>

 Output:
Thread <threadName> priority set to <priority>

<img width="446" height="162" alt="image" src="https://github.com/user-attachments/assets/34ea0963-bc35-4abf-9999-705d2a89752b" />

## AIM:
To write a Java program to read a thread name and priority from the user, set them to a new thread, and display the thread name and priority.

## ALGORITHM :
1. Start the program.
2. Read the thread name and priority from the user.
3. Create a new Thread object.
4. Set the name and priority of the thread.
5. Display the thread name and priority.
6. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Synchronization concept using Java
Developed by: Lenasri R 
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String name = sc.nextLine();
        int priority = sc.nextInt();

        Thread t = new Thread();
        t.setName(name);
        t.setPriority(priority);

        System.out.println("Thread " + t.getName() + " priority is " + t.getPriority());

        sc.close();
    }
}
~~~
## OUTPUT:

<img width="893" height="352" alt="image" src="https://github.com/user-attachments/assets/f297bec3-8b07-49e1-af93-88648086b15b" />

## RESULT:
Thus, the Java program to set and display the name and priority of a thread was executed successfully.
