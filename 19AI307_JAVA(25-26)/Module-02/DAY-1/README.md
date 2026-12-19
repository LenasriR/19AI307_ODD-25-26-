# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class Book with attributes title, author, price. Create 2 objects and print their details.

<img width="638" height="185" alt="image" src="https://github.com/user-attachments/assets/a8b2d5cc-0be6-440e-9135-e308c10112cc" />

## AIM:
To create a Java class Book with attributes title, author, and price, create two objects, and print their details.

## ALGORITHM :

1. Start the program.
2. Create a class named Book.
3. Declare the attributes title, author, and price.
4. Create a method to display the book details.
5. Create two objects of the Book class.
6. Read the title, author, and price for both books.
7. Display the details of both books.
8. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Class and Objects using Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;


public class Book {
    String title;
    String author;
    double price;
    
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Book b1 = new Book();
        b1.title = sc.next();
        b1.author = sc.next();
        b1.price = sc.nextDouble();

        Book b2 = new Book();
        b2.title = sc.next();
        b2.author = sc.next();
        b2.price = sc.nextDouble();

        System.out.println(b1.title + " | " + b1.author + " | Rs." + b1.price);
        System.out.println(b2.title + " | " + b2.author + " | Rs." + b2.price);

        sc.close();
    }
}

~~~
## OUTPUT:

<img width="1058" height="353" alt="image" src="https://github.com/user-attachments/assets/c276f463-3c6e-42a1-a8fd-85d7489d0cd8" />

## RESULT:

Thus, the Java program to create two Book objects and display their details was executed successfully.
