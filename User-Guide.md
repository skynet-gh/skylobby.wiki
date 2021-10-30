# User Guide

skylobby is a desktop client for [Spring](https://springrts.com/) games.

## Installation

[Download the installer for your platform from the latest release](https://github.com/skynet-gh/skylobby/releases). Or you can try the `.jar` file, but you will need [Java 14+](https://adoptium.net/).

### Windows

Download and run the [`.msi` installer](https://github.com/skynet-gh/skylobby/releases/download/0.7.4/skylobby-0.7.4_windows.msi).

If you see a `Windows protected your PC` warning, you will have to click "More info" under the message, and then click "Run anyway".

Follow the instructions in the installer, then you should see `skylobby` in your start menu.

### Linux

Try the `.deb` if on Debian based systems like Ubuntu, or run the `.jar` directly.

There is also an [Arch package here](https://aur.archlinux.org/packages/skylobby-git/).

### Mac

Try the `.dmg` package or run the `.jar` directly.

### Jar

You can find the recommended JVM flags to use in the [`jvm-flags` file](https://github.com/skynet-gh/skylobby/blob/master/jvm-flags). Currently they are:

```
-server -Xmx2g -XX:+ExitOnOutOfMemoryError -XX:+DoEscapeAnalysis -XX:+UseCompressedOops
```

so you can start the skylobby jar with, for example:

```
java -server -Xmx2g -XX:+ExitOnOutOfMemoryError -XX:+DoEscapeAnalysis -XX:+UseCompressedOops -jar skylobby-0.7.4_windows.msi
```

## Replays

Once you have installed and started skylobby, you should see a window like this:

[[images/settings.png]]

You may want to point skylobby at your existing Spring install, so click the settings button in the bottom right. You should see a new window where you can set the Spring directory in the top left. For example for BAR:

[[images/spring-dir.png]]

Or set a directory manually with the button on the right. The Spring directory for BAR is `data/` within your BAR install.

You can close the settings window. Now back on the main window, click one of the replays buttons:

[[images/replays-buttons.png]]

You should see a window like this:

[[images/replays.png]]

If you don't see any replays, click the Refresh button near the top. You might also have a file association for replays to skylobby, so you can open them and it should bring you to this view (replays are stored in the `demos/` folder in your Spring directory).

Once you have replays loaded, select the one you want to watch. You should see panels for engine, game, and map indicating whether you have them or not. Click the buttons in these panels to resolve any missing resources.

Once it is all green, you should see a Watch button to start the replay.