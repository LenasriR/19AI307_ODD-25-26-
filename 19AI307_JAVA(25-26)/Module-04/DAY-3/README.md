# Ex.No:4(C)  COMPOSITION IN JAVA

## QUESTION:
Implement a system where a Library contains multiple Book objects. Each Book is created inside the Library. Books can't exist independently (Composition).

<img width="571" height="348" alt="image" src="https://github.com/user-attachments/assets/464b0655-ffaf-46a3-aedf-1d8f95cd46ce" />

## AIM:
To write a Java program to implement Composition by creating a Library class that contains multiple Book objects, where books are created inside the Library.

## ALGORITHM :
1. Start the program.
2. Create a Book class with attributes title and author.
3. Create a Library class that contains a collection of Book objects.
4. Create a method inside the Library to add books.
5. Read the number of books from the user.
6. Read the title and author of each book.
7. Create each Book object inside the Library class.
8. Display all the books in the library with their titles and authors.
9. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Composition Concepts in Java
Developed by: Lenasri R
RegisterNumber: 212225040199 
*/
```

## SOURCE CODE:
~~~

import java.util.*;

public class CompositionExample {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Library library = new Library();

        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String title = sc.nextLine();
            String author = sc.nextLine();
            library.addBook(title, author);
        }

        library.showBooks();
        sc.close();
    }
}

class Book {
    private String title;
    private String author;

    public Book(String title, String author) {
        this.title = title;
        this.author = author;
    }

    public String getDetails() {
        return title + " by " + author;
    }
}

class Library {
    ArrayList<Book> books = new ArrayList<>();

    public void addBook(String title, String author) {
        Book b = new Book(title, author);
        books.add(b);
    }

    public void showBooks() {
        System.out.println("Books in Library:");
        for (Book b : books) {
            System.out.println("- " + b.getDetails());
        }
    }
}
~~~
## OUTPUT:

<img width="1083" height="657" alt="image" src="https://github.com/user-attachments/assets/64baa84b-c811-4294-b38d-74ec5bc58337" />

## RESULT:
Thus, the Java program to implement Composition by creating multiple Book objects inside a Library class was executed successfully.
