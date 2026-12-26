# Pong

A two-player Pong game built with Java and JavaFX. Both players share one keyboard, the ball bounces between two paddles, and the first player to reach 5 points wins.

This is a small learning project. There is no computer opponent, no sound, and no restart button: close the window and run it again for a rematch.

## Controls

- Player 1 (left paddle): `W` moves up, and `S` moves down.
- Player 2 (right paddle): the Up and Down arrow keys move the paddle.

## Build and run

You need a JDK (17 or newer) and the [JavaFX SDK](https://openjfx.io/) for your
operating system. There is no Maven or Gradle build file in this repository,
so compile and run it directly with `javac` and `java`.

Set `PATH_TO_FX` to the `lib` folder of your JavaFX SDK, then run these
commands from the root of this repository.

Windows (PowerShell):

```powershell
$env:PATH_TO_FX = "C:\path\to\javafx-sdk\lib"
javac --module-path $env:PATH_TO_FX --add-modules javafx.controls -d out Pong\Pong\src\application\PongGame.java
java --module-path $env:PATH_TO_FX --add-modules javafx.controls -cp out application.PongGame
```

macOS or Linux:

```bash
export PATH_TO_FX=/path/to/javafx-sdk/lib
javac --module-path "$PATH_TO_FX" --add-modules javafx.controls -d out Pong/Pong/src/application/PongGame.java
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out application.PongGame
```

## Project layout

- `Pong/Pong/src/application/PongGame.java` - the whole game: rendering, ball and paddle movement, scoring, and keyboard input.
- `Pong/Pong/src/module-info.java` - the Java module declaration, for IDEs that build it as a module.
