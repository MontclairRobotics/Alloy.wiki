### Auto Mode Creation
An Auto mode in alloy can be created in multiple different ways. 
Auto modes can be created in a default way like you would normally using the FTC robot libraries, doing it this way you can use as much or as little of the alloy framework as you want.

#### Creating a Simple Alloy Autonomous (Recommended for people that may not be as experienced with code)

The easiest way to make a quick, simple, and easy to read. The first step to creating an auto this way, is to extend SimpleAutonomous.java, you will then have to implement all unimplemented methods, in this case setup()
```Java
public class ExampleAuto extends SimpleAutonomous{
   @Override
   public void setup(){
   
   }
}
```

Once you have done this you can start adding commands to the auto mode in the setup method of the class. there are certain predefined methods in Alloy like driving and turning, as well as turning motors. There is also the ability to expand on the predefined methods and add your own, you can read about that [here](). An example of an automode that drives in a square with side length 10in would look like this
```Java
public class SquareAuto extends SimpleAutonomous{
   @Override
   public void setup(){
       drive(10);
       turn(90);
       drive(10);
       turn(90);
       drive(10);
       turn(90);
       drive(10);
       turn(90)
   }
}
```

the same example could look like this
```Java
public class SquareAuto extends SimpeAutonomous{
   @Override
   public void setup(){
       for(int i = 0; i < 4; 1++){
           drive(10);
           turn(90);
       }
   }
}
```

When you tell the auto mode to execute commands it adds the commands to the state machine and then executes the states in the order that they were added so things like the example posted above are possible


## Which auto structure should you use?

|      	| Default FTC autonomous                                                                                      	| Simple Auto                                                                                                                                                      	| Alloy auto                                                                                                                                     	|
|------	|-------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------	|
| Pros 	| - Most customizable <br> - Easy to integrate                                                                    	| - Easy straightforward to code <br> - Best for new coders <br> - Abstracts away more complex concepts making anyone able to write extensive auto code                      	| - Good mix between both <br> - Allows for more complex, versatile auto modes <br> - Incorporates tools for creating high functioning auto modes           	|
| Cons 	| - Requires most experience <br> - Requires user to code a lot of functionality themselves <br> - Lacking in features 	| - Customization is possible, but more difficult <br> - Messing with the core framework can cause problems - <br> Default methods may not be the best for each year's game  	|- Slightly more complicated than simple auto <br> - Some limitations on what can be done easily, but with modifications mostly anything is possible 	|