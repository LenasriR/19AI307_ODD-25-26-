# Ex.No:2(C) ACCESS SPECIFIERS

## QUESTION:
Write a Java program to create a class called Employee with private instance variables employee_id, employee_name, and employee_salary. Provide public getter and setter methods to access and modify the id and name variables, but provide a getter method for the salary variable that returns a formatted string 

public class Employee {
    
    private int employee_id;
    private String employee_name;
    private double employee_salary;

    
    public int getEmployeeId() {
        return employee_id;
    }
    public void setEmployeeId(int employee_id) {
        this.employee_id = employee_id;
    }

    
    public String getEmployeeName() {
        return employee_name;
    }
    public void setEmployeeName(String employee_name) {
        this.employee_name = employee_name;
    }

  
    public void setEmployeeSalary(double employee_salary) {
        this.employee_salary = employee_salary;
    }

   
    public String getFormattedSalary() {
        return String.format("₹%.2f", employee_salary);
    }
}

## AIM:

To write a Java program to create an Employee class with private instance variables and public getter and setter methods to implement encapsulation.

## ALGORITHM :

1. Start the program.
2. Create a class named Employee.
3. Declare private variables employee_id, employee_name, and employee_salary.
4. Create public getter and setter methods for employee ID and employee name.
5. Create a setter method to modify employee salary.
6. Create a getter method that returns the salary as a formatted string with the rupee symbol and two decimal places.
7. Display the employee details using the getter methods.
8. Stop the program.
   
## PROGRAM:
 ```
/*
Program to implement a Access Specifiers using Java
Developed by: Lenasri R
RegisterNumber: 212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
class prog{
    private int employee_id;
    private String employee_name;
    private double employee_salary;
    
    public int getEmployeeId(){
        return employee_id;
    }
    public String getEmployeeName(){
        return employee_name;
    }
    public String getFormattedSalary(){
        return String.format("%.2f", employee_salary);
    }
    public void setEmployeeId(int employee_id){
        this.employee_id = employee_id;
    }
    public void setEmployeeName(String employee_name){
        this.employee_name = employee_name;
    }
    public void setEmployeeSalary(double employee_salary){
        this.employee_salary = employee_salary;
    }
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int employee_id = sc.nextInt();
        String employee_name = sc.next();
        double employee_salary = sc.nextDouble();
        
        prog obj = new prog();
        obj.setEmployeeId(employee_id);
        obj.setEmployeeName(employee_name);
        obj.setEmployeeSalary(employee_salary);
        
        System.out.println("Employee 1");
        System.out.println("ID: " +obj.getEmployeeId());
        System.out.println("Name: " +obj.getEmployeeName());
        System.out.println("Salary: ₹" +obj.getFormattedSalary());
    }
}
~~~
## OUTPUT:

<img width="753" height="561" alt="image" src="https://github.com/user-attachments/assets/3817716d-a4f7-46f5-96f6-63b23fb30a77" />

## RESULT:

Thus, the Java program to implement encapsulation using private instance variables and public getter and setter methods in the Employee class was executed successfully.
