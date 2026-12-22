# Ex.No:4(B)  IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM 

## QUESTION:
In a gaming lounge, there is only one master console power switch that controls all gaming consoles. Whenever a player turns on any console, it internally triggers the master power. The master switch must ensure only one instance is ever created, regardless of how many times it's accessed, to prevent power fluctuations.

Every time a player accesses the master switch, it logs an access count. Since the switch is Singleton, the count should increment globally and reflect shared state.

Input Format:

n
[Player1]
[Player2]
...
First line: Integer n – number of players turning on consoles

Next n lines: Each line contains the player's name.

Output Format:
For each player, print:

[PlayerName] accessed Master Power Switch. Total accesses so far: [count]

<img width="725" height="296" alt="image" src="https://github.com/user-attachments/assets/1a650c74-5f3c-47fd-aac8-e7e3327ca4e3" />

## AIM:
To write a Java program to implement the Singleton Design Pattern using a Master Power Switch class that maintains a single instance and a globally shared access count.

## ALGORITHM :
1. Start the program.
2. Create a class MasterPowerSwitch with a private static instance variable.
3. Declare a private constructor to prevent object creation from outside the class.
4. Create a public static method to return the single instance of the class.
5. Declare a static variable to maintain the access count.
6. Create a method to increment the access count whenever the master switch is accessed.
7. Read the number of players n.
8. Read each player's name.
9. Access the singleton instance and increment the access count for each player.
10. Display the player's name and the total access count.
11. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a SOLID Principles in Java Program
Developed by: Lenasri R
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~

import java.util.*;

class MasterPowerSwitch {
    private static MasterPowerSwitch obj;
    private static int count = 0;

    private MasterPowerSwitch() {
    }

    public static MasterPowerSwitch getInstance() {
        if (obj == null) {
            obj = new MasterPowerSwitch();
        }
        return obj;
    }

    public int logAccess() {
        count++;
        return count;
    }
}

public class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String player = sc.nextLine();
            MasterPowerSwitch power = MasterPowerSwitch.getInstance();
            int count = power.logAccess();
            System.out.println(player + " accessed Master Power Switch. Total accesses so far: " + count);
        }
    }
}

~~~
## OUTPUT:

<img width="1328" height="433" alt="image" src="https://github.com/user-attachments/assets/86057b21-3ca8-48b9-b002-5e68c4290ebb" />

## RESULT:
Thus, the Java program to implement the Singleton Design Pattern with a shared access count for multiple players was executed successfully.
