### Basic Checkpoints

Using the ParkourManager, you can easily create a blank checkpoint and configure it for your course like so:

```java
Location checkpointLocation = getCheckpointLocationSomehow();

Checkpoint checkpoint1 = parkourManager.createCheckpoint()
    .setLocation(getCheckpointLocationSomehow());
```

### Checkpoint Radius

When specifying the checkpoint location, you can also specify a radius for the location. If a player enters within the radius, the checkpoint will still work. This is intended for parkour courses with checkpoints on platforms. Here's an example:

```java
Location checkpointLocation = getCheckpointLocationSomehow();

Checkpoint checkpoint1 = parkourManager.createCheckpoint()
    .setLocation(getCheckpointLocationSomehow(), 2);
```

This would create a 5x5x5 square with the specified location in the center and any player who enters within that location would be treated as if they entered the actual checkpoint location.