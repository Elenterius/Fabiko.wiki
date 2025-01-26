If you'd like to see what the Fabiko library does, then
a [YouTube demonstration video](https://www.youtube.com/watch?v=D9-V66m9DVI) from the **original** Caliko library is
available.

If you'd like to experiment with the demo yourself then you can either download
a [release](https://github.com/Elenterius/Fabiko/releases)
or you can use git to clone the repository and run/build/install the application via **gradle**.

### Requirements

- Linux, FreeBSD, macOS or Windows
- OpenGL 3.3 or newer
- Java 21 or newer

### Gradle

Run via Gradle:

```gradle
gradlew run
```

Install via Gradle:

```gradle
gradlew installDist
```

Once installed the application can be found inside `/demo/build/install/Fabiko-Demo/` and started via the startup
scripts inside the `/Fabiko-Demo/bin` folder.

### Controls

Holding the LMB and moving the mouse allows you to look around.

The keyboard controls used in the demo are listed below:

| Input      | Action                                       |
|------------|----------------------------------------------|
| Esc        | Exit demo                                    |
| ←, →       | Previous/Next demo                           |
| ENTER      | Toggle pausing moving target                 |
| ↑, ↓       | n/a                                          |
| W, A, S, D | Move camera forward/back/left/right          |
| SPACE      | Move camera up                               |
| LEFT SHIFT | Move camera down                             |
| P          | Toggle orthographic / perspective projection |
| F          | Toggle fixed-base mode                       |
| R          | Rotate base locations                        |
| C          | Toggle drawing constraints                   |
| X          | Toggle drawing axes                          |
| M          | Toggle drawing models                        |
| L          | Toggle drawing lines                         |
