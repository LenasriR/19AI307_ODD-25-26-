# Ex.No:4(D) DESIGN PATTERN -- ABSTRACT FACTORY

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types

<img width="346" height="175" alt="image" src="https://github.com/user-attachments/assets/0f39b121-cb9e-429f-93ac-0aa876b009ab" />

## AIM:
To implement the Abstract Factory Design Pattern to create Button and Checkbox UI components for Dark and Light themes.

## ALGORITHM :
1. Start the program.
2. Create interfaces Button and Checkbox.
3. Create DarkButton and DarkCheckbox classes.
4. Create LightButton and LightCheckbox classes.
5. Create an interface UIFactory to create Button and Checkbox.
6. Implement DarkFactory and LightFactory.
7. Read the theme from the user.
8. Select the appropriate factory based on the theme.
9. Create the UI components and display their types.
10. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Abstract Factory Pattern using Java
Developed by:Lenasri R 
RegisterNumber: 212225040199
*/
```

## SOURCE CODE:
~~~


import java.util.Scanner;

interface Button {
    void create();
}

interface Checkbox {
    void create();
}

class DarkButton implements Button {
    public void create() {
        System.out.println("Dark Button created");
    }
}

class DarkCheckbox implements Checkbox {
    public void create() {
        System.out.println("Dark Checkbox created");
    }
}

class LightButton implements Button {
    public void create() {
        System.out.println("Light Button created");
    }
}

class LightCheckbox implements Checkbox {
    public void create() {
        System.out.println("Light Checkbox created");
    }
}

interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class DarkFactory implements UIFactory {
    public Button createButton() {
        return new DarkButton();
    }

    public Checkbox createCheckbox() {
        return new DarkCheckbox();
    }
}

class LightFactory implements UIFactory {
    public Button createButton() {
        return new LightButton();
    }

    public Checkbox createCheckbox() {
        return new LightCheckbox();
    }
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String theme = sc.next();

        UIFactory factory = null;

        if (theme.equals("dark")) {
            factory = new DarkFactory();
        } else if (theme.equals("light")) {
            factory = new LightFactory();
        } else {
            System.out.println("Invalid theme");
            return;
        }

        factory.createButton().create();
        factory.createCheckbox().create();
    }
}
~~~
## OUTPUT:

<img width="692" height="332" alt="image" src="https://github.com/user-attachments/assets/20a5de9f-cf24-4ce8-ba8f-1fd9c2b708f1" />

## RESULT:
Thus, the Java program to implement the Abstract Factory Design Pattern for Dark and Light UI themes was executed successfully.
