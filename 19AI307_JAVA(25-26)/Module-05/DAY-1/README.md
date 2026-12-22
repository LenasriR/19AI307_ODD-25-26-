# Ex.No:5(A) INPUTSTREAMREADER 

## QUESTION:
Write a Java program to write characters to a file using FileWriter.
<img width="417" height="165" alt="image" src="https://github.com/user-attachments/assets/2f1eedf1-0057-45d6-9458-366e8bd7219b" />

## AIM:
To write a Java program to write characters into a file using FileWriter.

## ALGORITHM:
1. Start the program.
2. Import the java.io.FileWriter package.
3. Create a FileWriter object to open a file.
4. Write characters or a string into the file using the write() method.
5. Close the file using the close() method.
6. Display a message indicating that the file was written successfully.
7. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a InputStreamReader using Java
Developed by: Lenasri R 
RegisterNumber:212225040199  
*/
```

## SOURCE CODE:
~~~
import java.io.FileWriter;
import java.io.IOException;
import java.util.Scanner;

public class WriteFileUsingFileWriter {
    public static void main(String[] args) {
    //write your code here
    Scanner sc = new Scanner(System.in);
    String fileName = sc.next();
    String content = sc.next();
    try{
        FileWriter fw = new FileWriter(fileName);
        fw.write(content);
        System.out.println("File written successfully.");
    }
    catch(Exception e){
        System.out.println(e.getMessage());
    }
    sc.close();
    }
}
~~~
## OUTPUT:

<img width="1007" height="422" alt="image" src="https://github.com/user-attachments/assets/3283688e-d1f4-492d-a5ea-4490348275ad" />

## RESULT:
Thus, the Java program to write characters to a file using FileWriter was executed successfully.
