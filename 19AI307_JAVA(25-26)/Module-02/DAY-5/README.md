# Ex.No:2(E) ACCESS MODIFIERS

## QUESTION:
Create a class College with a final variable universityName = "Saveetha University". Create objects and print the name.
~~~
class College {
    final String universityName = "Saveetha University";
}

class prog {
    public static void main(String[] args) {
       // Your Code here
    }
}
~~~

<img width="267" height="147" alt="image" src="https://github.com/user-attachments/assets/685939e5-a49d-4948-a221-bf2baa0445f8" />

## AIM:
To write a Java program to create a College class with a final variable universityName and print its value using an object.

## ALGORITHM :

1. Start the program.
2. Create a class named College.
3. Declare a final variable universityName and initialize it with "Saveetha University".
4. Create an object of the College class.
5. Access and print the final variable using the object.
6. Stop the program.

## PROGRAM:
 ```
/*
Program to implement a Access Modifiers using Java
Developed by: Lenasri R 
RegisterNumber: 212225040199
*/
```

## SOURCE CODE:
~~~
class College{
    final String universityName = "Saveetha University";
}
class prog{
    public static void main(String[] args){
        College obj = new College();
        System.out.println(obj.universityName);
    }
}
~~~
## OUTPUT:

<img width="702" height="255" alt="image" src="https://github.com/user-attachments/assets/6f14a914-d0e5-4937-b452-4ab2be19ac1e" />

## RESULT:
Thus, the Java program to create a College class with a final variable and print its value using an object was executed successfully.
