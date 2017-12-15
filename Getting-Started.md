# This tutorial will walk you through setting an alloy robot

**Note:** You must first set up an FTC robot project using the official FTC project files, this can be found 
[Here](https://github.com/ftctechnh/ftc_app) 

### Step 1:
The first thing when setting up an Alloy robot is to download the .jar file and add it as a dependancy you can get that [Here]()


### Step 2: 
Once you have everything set up you can now start writing code for your robot. 
The first thing you should do is create a class named *Robot*, this is where you will be writing the main code for the robot.

**Note:** You can organize your code how you want, but in keeping with conventions the code will be stored in TeamCode/src/main/java/org/firstinspires/ftc/teamcode

All robots using Alloy as their core framework need to extend the [Alloy](https://github.com/GarrettBurroughs/Alloy/blob/master/src/main/java/org/montclairrobotics/alloy/core/Alloy.java) Class
```Java
public class robot extends Alloy{
}
```

After this you will need to implement the methods that come from the [Alloy](https://github.com/GarrettBurroughs/Alloy/blob/master/src/main/java/org/montclairrobotics/alloy/core/Alloy.java) Class, the initialization() and periodic() methods. 

```Java
public class robot extends Alloy{
    @Override
    public void initialization(){
    }
    
    @Override
    public void periodic(){
    }
}
```