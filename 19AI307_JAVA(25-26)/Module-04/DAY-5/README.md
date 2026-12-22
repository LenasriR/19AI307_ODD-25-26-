# Ex.No:4(D) DESIGN PATTERN  ---- BEHAVIOUR PATTERN

## QUESTION:
You are asked to simulate a simple Shape Drawing Tool using the Factory Design Pattern in Java.
You will implement a Shape interface with concrete classes for different shapes (Circle, Square, Rectangle). Using a ShapeFactory, your program will take shape names from user input and draw them accordingly. If the shape is unknown, print an error message.

Requirements:
Create a Shape interface with a draw() method.
Implement Circle, Square, and Rectangle classes that implement Shape and override the draw() method to print a specific message.
Implement a ShapeFactory class that returns the correct shape instance based on input.
In your main method, continuously read shape names from the user (using Scanner) until they type "exit" (case-insensitive).
For each valid shape name, create the shape and call draw().
For invalid shapes, print: Invalid shape: <name>

<img width="390" height="248" alt="image" src="https://github.com/user-attachments/assets/fadfaeb2-6d52-41c0-965f-327463b771ad" />

## AIM:
To implement the Factory Design Pattern in Java to create and draw different shapes based on user input.

## ALGORITHM :
1. Start the program.
2. Create a Shape interface with a draw() method.
3. Implement Circle, Square, and Rectangle classes.
4. Create a ShapeFactory class to return the appropriate shape object based on the input.
5. Read shape names continuously using Scanner.
6. If the input is exit, terminate the program.
7. If the shape is valid, call the draw() method.
8. Otherwise, print Invalid shape: <name>.
9. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Behaviour Pattern using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;

interface Shape {
    void draw();
}

class Circle implements Shape{
    public void draw(){
        System.out.println("Drawing Circle");
    }
}

class Square implements Shape {
    public void draw() {
        System.out.println("Drawing Square");
    }
}

class Rectangle implements Shape{
    public void draw() {
        System.out.println("Drawing Rectangle");
    }
}

class ShapeFactory {
    public Shape getShape(String type) {
        switch (type.toLowerCase()) {
            case "circle":
                return new Circle();
            case "square":
                return new Square();
            case "rectangle":
                return new Rectangle();
            default:
                return null;
        }
    }
}

public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        ShapeFactory factory = new ShapeFactory();
        while(true) {
            String input = sc.nextLine();
            if(input.equalsIgnoreCase("exit")){
                break;
            }
            Shape shape = factory.getShape(input);
            if(shape != null){
                shape.draw();
            }
            else{
                System.out.println("Invalid shape: " + input);
            }
        }
        sc.close();
    }
}
~~~
## OUTPUT:

<img width="845" height="532" alt="image" src="https://github.com/user-attachments/assets/201be954-d503-47b6-b0a4-0f9a56e9f5a1" />

## RESULT:
Thus, the Java program to implement the Factory Design Pattern for a Shape Drawing Tool was executed successfully.
