# Ex.No:5(C)  FILE HANDLING USING JAVA
## QUESTION:
Write a Java program to write a string to a text file named output.txt.

<img width="341" height="150" alt="image" src="https://github.com/user-attachments/assets/98000b20-e233-41c8-8642-d32f7ab24d9e" />

## AIM:
To write a Java program to write a string into a text file named output.txt using file handling.

## ALGORITHM :
1. Start the program.
2. Import the required java.io package.
3. Create a FileWriter object for the file output.txt.
4. Write a string into the file using the write() method.
5. Close the file using the close() method.
6. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a File Handling using Java
Developed by: Lenasri R
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~
import java.io.*;
import java.util.Scanner;
public class main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        
        try{
            File f = new File("sample.txt");
            f.createNewFile();
            PrintWriter pw = new PrintWriter("output.txt");
            pw.write("content");
            System.out.println("Successfully wrote to the file.");
            pw.close();
        }
        catch(Exception e){
            System.out.println(e.getMessage());
        }
    }
}
~~~
## OUTPUT:

<img width="855" height="267" alt="image" src="https://github.com/user-attachments/assets/b5b1a1eb-4488-4997-a0ba-eeccd59f0df5" />

## RESULT:
Thus, the Java program to write a string into a text file named output.txt was executed successfully.
