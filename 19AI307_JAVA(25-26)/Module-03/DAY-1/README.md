# Ex.No:3(A) INHERITANCE AND AGGREGATION

## QUESTION:
Create a Super class Person with fields name and age. Create a subclass Student that inherits from Person and adds a field marks (integer). Implement a method in Student called calculateGrade() which returns the grade based on the marks:

Marks ≥ 90: Grade A

Marks ≥ 75 and < 90: Grade B

Marks ≥ 50 and < 75: Grade C

Marks < 50: Grade F

## AIM:
To write a Java program to implement inheritance by creating a superclass Person and a subclass Student, and calculate the grade based on the student's marks.

## ALGORITHM :
1. Start the program.
2. Create a superclass Person with fields name and age.
3. Create a subclass Student that inherits from Person and adds an integer field marks.
4. Implement a method calculateGrade() in the Student class.
5. If marks are 90 or above, return Grade A.
6. If marks are 75 or above, return Grade B.
7. If marks are 50 or above, return Grade C.
8. Otherwise, return Grade F.
9. Display the calculated grade.
10. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Inheritance and Aggregation using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
class Person{
    String name;
    int age;
    
    Person(int age, String name){
        this.age = age;
        this.name = name;
    }
}
class Student extends Person{
    int marks;
    Student(int age, String name, int marks){
        super(age, name);
        this.marks = marks;
    }
    String calculateGrade(){
        if(marks >= 90)
           return "A";
        else if(marks >= 75)
           return "B";
        else if(marks >= 50)
           return "C";
        else 
           return "F";
    }
}
class prog{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        String name = sc.next();
        int age = sc.nextInt();
        int marks = sc.nextInt();
        
        Student obj = new Student(age, name, marks);
        System.out.println("Name: " +obj.name);
        System.out.println("Age: " +obj.age);
        System.out.println("Marks: " +obj.marks);
        System.out.println("Grade: " +obj.calculateGrade());
        sc.close();
        
    }
}
~~~
## OUTPUT:

<img width="630" height="671" alt="image" src="https://github.com/user-attachments/assets/6174b661-7f07-4a56-9cef-d3c5f467065a" />

## RESULT:
Thus, the Java program to implement inheritance and calculate the student's grade based on marks was executed successfully.
