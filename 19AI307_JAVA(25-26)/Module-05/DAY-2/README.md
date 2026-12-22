# Ex.No:5(B) SERIALIZATION AND DESERIALIZATION 

## QUESTION:
Write a Java program to serialize a collection of objects (like ArrayList<Student>) into a file.

<img width="762" height="282" alt="image" src="https://github.com/user-attachments/assets/561f8e83-d8ef-43f7-9885-ae596eca1ca5" />

## AIM:
To write a Java program to serialize a collection of Student objects using ArrayList and store them in a file, then deserialize the objects and display their details.

## ALGORITHM :
1. Start the program.
2. Create a Student class implementing the Serializable interface.
3. Declare the variables id, name, and marks in the Student class.
4. Create an ArrayList to store Student objects.
5. Read the number of students and their details from the user.
6. Add each Student object to the ArrayList.
7. Serialize the ArrayList into students.dat using ObjectOutputStream.
8. Display the serialization success message.
9. Deserialize the objects from students.dat using ObjectInputStream.
10. Display the deserialization success message and student details.
11. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Serialization and Deserialization using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.io.*;
import java.util.*;

// Student class must implement Serializable
class Student implements Serializable {
    private static final long serialVersionUID = 1L;

    private int id;
    private String name;
    private double marks;

    public Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    @Override
    public String toString() {
        return "Student{id=" + id + ", name='" + name + "', marks=" + marks + "}";
    }
}

public class StudentSerializationUserInput {

    // Serialize list of students
    public static void serializeStudents(List<Student> students, String fileName) {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(fileName))) {
            oos.writeObject(students);
            System.out.println("Students serialized successfully into: " + fileName);
        } catch (IOException e) {
            System.out.println("Error during serialization: " + e.getMessage());
        }
    }

    // Deserialize list of students
    @SuppressWarnings("unchecked")
    public static List<Student> deserializeStudents(String fileName) {
        List<Student> students = null;
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(fileName))) {
            students = (List<Student>) ois.readObject();
            System.out.println("Students deserialized successfully from: " + fileName);
        } catch (IOException | ClassNotFoundException e) {
            System.out.println("Error during deserialization: " + e.getMessage());
        }
        return students;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        List<Student> students = new ArrayList<>();

        int n = scanner.nextInt();
        scanner.nextLine(); // consume newline
        for(int i=1; i<=n; i++){
            int id = scanner.nextInt();
            String name = scanner.next();
            double mark = scanner.nextDouble();
            students.add(new Student(id,name, mark));
        }
        String fname = "students.dat";
        serializeStudents(students, fname);
        List<Student> deserializedStudents = null;
        deserializedStudents =  deserializeStudents(fname);
        
        // Write your code here

        // Display deserialized data
        if (deserializedStudents != null) {
            System.out.println("\nDeserialized Students:");
            for (Student s : deserializedStudents) {
                System.out.println(s);
            }
        }

        scanner.close();
    }
}
~~~
## OUTPUT:

<img width="1335" height="511" alt="image" src="https://github.com/user-attachments/assets/37c257af-9680-45a0-91b6-1d52c30e568b" />

## RESULT:
Thus, the Java program to serialize and deserialize a collection of Student objects using ArrayList and file handling was executed successfully.
