# Simple Game Package for Itch.io/Steam/Etc

## Folder Structure
The base install folder will have the Skylobby jar file and a folder designated to be your spring data folder. Inside the designated spring data folder you would add your games, maps, and engine directory.

If you want to have music played by the lobby in the background, you will need a dedicated folder for that. Currently skylobby only will play mp3 and wav files.

Next you need a folder to house OpenJDK. It is recommended that you use the latest OpenJDK (16.xx as of writing this). It can be downloaded from https://jdk.java.net/16/

An example of folder structure might look something like this:
![Base folder structure](https://i.imgur.com/Lijkwr2.png)

And then spring data folder would look something like this:
![Spring data folder structure](https://i.imgur.com/1Wi1SWz.png)

## Splash Screens
Skylobby supports splash screens, and it is recommended that you use one. Sometimes openjdk can take a little bit to initialize. Having a splash screen gives some feedback to the user that something is happening.

Here is an example of a splash screen that might be appropriate:
![Example Splash Screen](https://i.imgur.com/beNmDYr.png)

## Launching Skylobby
You will need some way to invoke skylobby with arguments. There are multiple ways to do this, but for both windows and linux the most simplistic methods are to use batch files and shell scripts.

Windows Batch file example:
```
"%cd%\OpenJDK16\bin\java.exe" -jar -splash:evoskylobbysplash.png "%cd%\skylobby-0.3.66-windows.jar" --spring-root "%cd%\springdata" --server-url "lobby.springrts.com:8200" --skylobby-root "%cd%" --chat-channel "evolution" --filter-battles "Evolution RTS" --window-maximized --css-file "slate.css" --replay-source "%cd%\springdata\demos" --no-update-check --music-dir "%cd%\lobbymusic" --music-volume "0.2"
```

Linux Shell Script example:
```
#!/bin/bash
chmod +x -R *
"./OpenJDK16/bin/java" -jar -splash:evoskylobbysplash.png "skylobby-0.3.66-linux.jar" --spring-root "./springdata/" --server-url "lobby.springrts.com:8200" --skylobby-root "./" --chat-channel "evolution" --filter-battles "Evolution RTS" --window-maximized --css-file "slate.css" --replay-source "./springdata/demos/" --no-update-check --music-dir "./lobbymusic/" --music-volume "0.2"
```

As you can see, there are many arguments available which are covered on the skylobby launch arguments page.

## Itch.io .toml files
In order for itch to know what to execute when the launch button is pressed, you will nee a .toml file. There is a very lengthy rundown of how to set it up and what you can do with it over on the itch.io wiki https://itch.io/docs/itch/integrating/manifest.html

But for purposes of this install method, we can get by with just this simple .toml file:
```
[[actions]]
name = "Launch (SkyLobby)"
path = "launch.bat"
```