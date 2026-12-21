# Ex.No:3(C) ABSTRACTION

## QUESTION:
Create an abstract class Employee with method calculatePay(). Extend it to HourlyEmployee and SalariedEmployee.

Input Format:

- The first line contains an integer:
    1 → for HourlyEmployee  
    2 → for SalariedEmployee

- If input is 1 (HourlyEmployee):
    The second line contains two values:
    - hours worked (integer)
    - rate per hour (double)

- If input is 2 (SalariedEmployee):
    The second line contains one value:
    - monthly salary (double)

Output Format:

- A single line containing the calculated pay formatted to two decimal places.

- <img width="242" height="282" alt="image" src="https://github.com/user-attachments/assets/f20203c3-4d51-421f-b28a-b8d5aabaa125" />

## AIM:
To write a Java program using an abstract class Employee with an abstract method calculatePay() and implement it in the subclasses HourlyEmployee and SalariedEmployee to calculate employee pay.

## ALGORITHM :
1. Start the program.
2. Create an abstract class Employee with an abstract method calculatePay().
3. Create a subclass HourlyEmployee that extends Employee.
4. Calculate hourly pay by multiplying hours worked by rate per hour.
5. Create a subclass SalariedEmployee that extends Employee.
6. Calculate salaried employee pay using the monthly salary.
7. Read the employee type from the user.
8. If the input is 1, read hours worked and rate per hour and calculate hourly pay.
9. If the input is 2, read monthly salary and calculate salaried pay.
10. Display the calculated pay formatted to two decimal places.
11. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Abstraction using Java
Developed by:Lenasri R 
RegisterNumber:  212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
abstract class Employee{
    abstract double calculatePay();
}
class hourlyEmployee extends Employee{
    int hours;
    double rate;
    hourlyEmployee(int hours, double rate){
        this.hours = hours;
        this.rate = rate;
    }
    double calculatePay(){
        return hours*rate;
    }
    
}
class salariedEmployee extends Employee{
    double salary;
    salariedEmployee(double salary){
        this.salary = salary;
        
    }
    double calculatePay(){
        return salary;
    }
}
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int choice = sc.nextInt();
        Employee obj;
        
        if (choice == 1) {
            int hours = sc.nextInt();
            double rate = sc.nextDouble();
            obj = new hourlyEmployee(hours, rate);
        } else {
            double salary = sc.nextDouble();
            obj = new salariedEmployee(salary);
        }
        System.out.printf("%.2f", obj.calculatePay());
    }
}
~~~
## OUTPUT:

<img width="498" height="365" alt="image" src="https://github.com/user-attachments/assets/ecfbf48a-7dc6-4c5c-9a13-f3fad2560317" />

## RESULT:
Thus, the Java program to calculate employee pay using an abstract class and inheritance was executed successfully.
