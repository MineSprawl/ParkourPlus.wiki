### Getting an instance

To create parkour courses and checkpoints, you must first retrieve an instance of the ParkourManager. This can be done using the static method, `ParkourAPI#getInstance` as shown below:

```java
ParkourManager parkourManager = ParkourAPI.getInstance();
```

### Creating a course

Using the ParkourManager, you can easily create a course and set the required properties, the starting location and the ending location like so:

```java
Location startLocation = getStartSomehow();
Location endLocation = getEndSomehow();

Course course = parkourManager.createCourse("my_cool_course")
    .setStart(startLocation)
    .setEnd(endLocation);
```

### Registering a course

After creating a course, you must register it for it to function which you can do by using the `ParkourManager#registerCourse(Course)` method.