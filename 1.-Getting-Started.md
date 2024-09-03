To start using the ParkourPlus API, you must add it to your build script. ParkourPlus uses gradle so the examples will also be using gradle however they should be easy enough to port over to maven.

### Adding the Repository

ParkourPlus uses jitpack as it's repository, you can add jitpack to your project like so:
```kt
repositories {
    maven { url "https://jitpack.io" }
}
```

### Adding the Dependency

You can add the dependency simply by adding the following to your dependencies section:

![Release](https://jitpack.io/v/MineSprawl/ParkourPlus.svg)

```kt
dependencies {
    compileOnly 'net.minesprawl:ParkourPlus:v1.0.1'
}
```