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