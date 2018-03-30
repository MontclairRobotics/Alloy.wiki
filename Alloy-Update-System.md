## Alloy Updater
The update system backend is quite complex and uses advanced java techniques like reflection to add things to the updater, but adding items to the updater is very simple.

## How to use it
Setting things to be updated is very easy, all you have to do is annotate the method with the `@Update` tag
Ex:
```Java
@Update
public void updateMethod(){
    // This code will run every loop
}
```

### Update Parameters

You can also add parameters to the annotation to control how and when the method is run.
By setting the "updateRate" argument, you can control how often the method gets updated, for example, an updateRate of 5 would run once every 5 loops, this way, things that are less important and more calculation heavy can be updated less often as to not affect the speed of the robot execution
Ex

```Java
@Update(updateRate=3)
public void secondaryUpdate(){
    // This code will run once every 3 loops
}
```

Finally, you can set a priority to your methods to change what order they update in, the higher the priority, the sooner it will be updated, for example, a method with a priority of 10 would update before a method with a priority of 5, this is important for things like calculating inputs before motor powers
Ex

```Java
@Update(priority=1)
public void updateDrive(){
    // This code will run second
}

@Update(priority=5)
public void controlUpdate(){
    // This code will run first
}
```


## How it works
*Warning: concepts used in the updater are rather advanced, do not try to change updater functionality if you do not know what you are doing*

The updater uses java reflections to get all of the update methods into the updater. Java reflection is a way to access methods, classes, and attributes without knowing their names. By getting all reflections in a package, the updater can then obtain all classes contained in that package. The updater is then able to get all methods with the `@Update` annotation. Once the methods have been obtained, the object updater can call those methods on specific objects. To invoke a method on an object, you need a reference to the, unless using a static method. This is why the `@Update` annotation can only be used in a component, because Alloy keeps a static reference to all of the components, so their respected methods can be called each update loop. 