# Ex.No:3(b) POLYMORPHISM

## QUESTION:
Write a Java program that calculates the area of different shapes using method overloading. Create a class AreaCalculator with:

area(int side) for square
area(int length, int breadth) for rectangle
area(double radius) for circle

<img width="473" height="212" alt="image" src="https://github.com/user-attachments/assets/5570e4f2-16df-4bd2-aca0-070bbcadee4d" />

## AIM:
To write a Java program to calculate the area of a square, rectangle, and circle using method overloading in the AreaCalculator class.

## ALGORITHM :
1. Start the program.
2. Create a class named AreaCalculator.
3. Define area(int side) to calculate the area of a square.
4. Define area(int length, int breadth) to calculate the area of a rectangle.
5. Define area(double radius) to calculate the area of a circle.
6. Create an object of the AreaCalculator class.
7. Call the overloaded methods and display the calculated areas.
8. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Polymorphism using Java
Developed by: Lenasri R
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
class AreaCalculator{
    void area(int side){
        System.out.println("Area of square: " + (side*side));
    }
    void area(int length, int breadth){
        System.out.println("Area of rectangle: " + (length*breadth));
    }
    void area(double radius){
        System.out.println("Area of circle: " + (Math.PI*radius*radius));
    }
}
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        AreaCalculator obj = new AreaCalculator();
        obj.area(sc.nextInt());
        obj.area(sc.nextInt(), sc.nextInt());
        obj.area(sc.nextDouble());
        sc.close();
    }
}
~~~
## OUTPUT:

<img width="953" height="485" alt="image" src="https://github.com/user-attachments/assets/e7b69392-cc85-4f3f-b1e8-bc842e932976" />

## RESULT:
Thus, the Java program to calculate the area of different shapes using method overloading was executed successfully.
