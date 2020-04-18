1)
## TO PUSH THE DISC FROM DISC HOLDER TO LAUNCHER
![image](https://user-images.githubusercontent.com/60070916/79479617-a9902780-802a-11ea-88ff-e24605bd38db.png)

2)
## TO INDICATE THE SUCCESSFUL LAUNCH OF DISC BY BLINKING LED

![image](https://user-images.githubusercontent.com/60070916/79481364-0391ec80-802d-11ea-939b-5403ca873922.png)

![image](https://user-images.githubusercontent.com/60070916/79481094-ab5aea80-802c-11ea-95f5-653696e208c5.png)


## TO CALCULATE DISTANCE OF DISC TRAVELED(Arduino code)
Code
#include <LiquidCrystal.h>
 
#define trigger 18
#define echo 19
 
LiquidCrystal lcd(2,3,4,5,6,7);
 
float time=0,distance=0;
 
void setup()
{
 lcd.begin(16,2);
 pinMode(trigger,OUTPUT);
 pinMode(echo,INPUT);
 lcd.print(" Ultra sonic");
 lcd.setCursor(0,1);
 lcd.print("Distance Meter");
 delay(2000);
 lcd.clear();
 lcd.print(" Circuit Digest");
 delay(2000);
}
 
void loop()
{
 lcd.clear();
 digitalWrite(trigger,LOW);
 delayMicroseconds(2);
 digitalWrite(trigger,HIGH);
 delayMicroseconds(10);
 digitalWrite(trigger,LOW);
 delayMicroseconds(2);
 time=pulseIn(echo,HIGH);
 distance=time*340/20000;
 lcd.clear();
 lcd.print("Distance:");
 lcd.print(distance);
 lcd.print("cm");
 lcd.setCursor(0,1);
 lcd.print("Distance:");
 lcd.print(distance/100);
 lcd.print("m");
 delay(1000);
}