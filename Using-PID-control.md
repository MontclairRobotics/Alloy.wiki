## What is PID?

PID is a control system that can automatically correct an error, given a current state and a target.
For example, with a thermostat, one way you could control the temperature is by outputting a certain amount of heat if it is under the target temperature, and then turning off the heat when it gets above this temperature. Although this would work, it would constantly be oscillating between hot and cold or at least a few degrees of the target. However, a PID controller would increase the amount of heat when it is far under the temperature, and slow down as it gets closer and closer to the target. Therefore, control the heat so it stays accurate and close to the target temperature.  

## How it works

PID control continuously calculates a correction on the error as a function of time e(t). It uses 3 terms: the proportional term <a href="https://www.codecogs.com/eqnedit.php?latex=e(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?e(t)" title="e(t)" /></a>, the derivative term <a href="https://www.codecogs.com/eqnedit.php?latex=\frac{de}{dt}e(t)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\frac{de}{dt}e(t)" title="\frac{de}{dt}e(t)" /></a>, and the integral term <a href="https://www.codecogs.com/eqnedit.php?latex=\int&space;e(t)&space;dt" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\int&space;e(t)&space;dt" title="\int e(t) dt" /></a> .
Each term can be tuned using the P, I, and D values so that some have more effect or weight on the correction. The resulting equation looks like this: 
<a href="https://www.codecogs.com/eqnedit.php?latex=P&space;*&space;e(t)&space;&plus;&space;D&space;*&space;\frac{\mathrm{d}&space;e}{\mathrm{d}&space;t}&space;&plus;&space;I&space;*&space;\int&space;e(t)&space;\mathrm{d}t" target="_blank"><img src="https://latex.codecogs.com/gif.latex?P&space;*&space;e(t)&space;&plus;&space;D&space;*&space;\frac{\mathrm{d}&space;e}{\mathrm{d}&space;t}&space;&plus;&space;I&space;*&space;\int&space;e(t)&space;\mathrm{d}t" title="P * e(t) + D * \frac{\mathrm{d} e}{\mathrm{d} t} + I * \int e(t) \mathrm{d}t" /></a>

## How to implement PID

Implementing PID is a rather simple process. The PID class takes care of the updating itself, so all you have to do is create the object, set the input and target, and apply the output. Tuning of the PID values will also be very important in order to get a working PID controller. 

### Step 1: Create the PID

``` Java
PID examplePID = new PID(0, 0, 0); 
// Right now this PID will not do anything because the weights are set to 0, we will change this later
```
That's it! That's how easy it is to make a PID, but now we have to set the target and input. For this example, we will use a motor being set to an encoder position. 

### Step 2: setting the target and input

``` Java
GenericMotor motor; // This is not a real motor class, just used for example purposes
PID examplePID = new PID(0, 0, 0); 
examplePID.setInput(
    new Input<Double>(){
        @Override
        public double get(){ return motor.getPosition; } // Set the input for the PID to the motors position
    }
);

examplePID.setTarget(500); // It will aim to get 500 encoder ticks

```
If you do not understand how alloy inputs class, see the [Input]() wiki page.

For the last step, we need to actually apply the output of the PID. In this case, the thing that we will be controlling is the motor power and we will do this by setting the motor power to the output of the PID using `PID.get()`. NOTE: Even though the PID updates itself, the thing using the PID still has to be updated to apply the correction. 

### Step 3: Applying the output

```Java
while(running){
    motor.setPower(examplePID.get());
}
```

## PID tuning

### Resources