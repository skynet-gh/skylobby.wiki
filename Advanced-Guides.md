Guides for less common use cases.

## Custom or pre-released engines

You will need to be able to extract `.7z` files, for example with [7-Zip](https://www.7-zip.org/) if on Windows.

1. Get engine archive. For example, from a [GitHub Actions build on BAR/spring](https://github.com/beyond-all-reason/spring/actions).

[[images/github-actions-engine.png]]

2. Extract engine archive into `engine` folder in your Spring directory. *The archives from GitHub Actions are `.zip` files with a `.7z` inside, so you need to extract twice!*

Global Spring dir in Settings

[[images/global-spring-dir.png]]

Server Spring dir override on Welcome page

[[images/server-spring-dir.png]]

Extracted engine dir

[[images/engine-dir.png]]

3. Connect to the server and battle room with the engine (or open a singleplayer battle).

4. Click the red `unsynced` button to force an engine refresh (or hit the `Reload engines` button in singleplayer).

You should now be able to join the battle, or start the singleplayer battle.