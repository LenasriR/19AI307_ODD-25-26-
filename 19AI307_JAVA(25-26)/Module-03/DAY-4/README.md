# Ex.No:3(D)    INTERFACE 

## QUESTION:
You are programming bots that analyze weather data. Each bot must implement a common interface and give a prediction.
 Bot Types:

SunBot: Predicts "HOT" if temperature > 30, else "MODERATE".
RainBot: Predicts "COLD" if temperature < 20, else "WARM".

Input:

temperature
botType (1 for SunBot, 2 for RainBot)Output:
Prediction as a string.

<img width="248" height="157" alt="image" src="https://github.com/user-attachments/assets/f0712899-21bc-4f8a-8620-4774c4ff3c36" />

## AIM:
To write a Java program using an interface to implement different weather prediction bots, namely SunBot and RainBot, based on the given temperature.

## ALGORITHM :
1. Start the program.
2. Create an interface with a method to predict weather.
3. Create a class SunBot that implements the interface.
4. If temperature is greater than 30, return HOT; otherwise, return MODERATE.
5. Create a class RainBot that implements the interface.
6. If temperature is less than 20, return COLD; otherwise, return WARM.
7. Read the temperature and bot type from the user.
8. If bot type is 1, use SunBot to predict the weather.
9. If bot type is 2, use RainBot to predict the weather.
10. Display the prediction as a string.
11. Stop the program.
## PROGRAM:
 ```
/*
Program to implement a Interface using Java
Developed by: Lenasri R
RegisterNumber: 212225040199
*/
```

## SOURCE CODE:
~~~
import java.util.Scanner;
interface Bot{
    void prediction();
}
class SunBot implements Bot{
    int temp;
    SunBot(int temp){
        this.temp = temp;
    }
    public void prediction(){
        if(temp > 30)
            System.out.println("HOT");
        else 
            System.out.println("MODERATE");
    }
}
class RainBot implements Bot{
    int temp;
    RainBot(int temp){
        this.temp = temp;
    }
    public void prediction(){
        if(temp < 20)
            System.out.println("COLD");
        else
            System.out.println("WARM");
    }
}
public class Main{
    public static void main(String[] args){
        Scanner sc = new Scanner(System.in);
        int temp = sc.nextInt();
        int type = sc.nextInt();
        Bot obj;
        
        if(type==1)
            obj = new SunBot(temp);
        else
            obj = new RainBot(temp);
        obj.prediction();
    }
}
~~~
## OUTPUT:

<img width="527" height="270" alt="image" src="https://github.com/user-attachments/assets/08b89106-368e-43a8-ad16-138ae2b225a3" />

## RESULT:
Thus, the Java program to implement weather prediction bots using an interface was executed successfully.
