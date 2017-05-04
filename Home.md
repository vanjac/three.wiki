Welcome to the three wiki! three is a 3d game engine with a map editor, written in Python and with Python scripting. It still has a lot of bugs and missing features - see the [issues](https://github.com/vanjac/three/issues) page.

Instructions to install three are [[here|Installation]].

After you install, you could try the [[Tutorial|Tutorial]] to learn how to use the map editor, or you could try an example game (see below).

# Starting

To use three, you need a [[game directory|Game-Directory]] to work with. Game directories contain all the data needed for a complete game, including maps, textures, materials, and scripts. See the [[Game Directory|Game-Directory]] page for more information. I've made an [example game](https://github.com/vanjac/three-demo-2), and there's also an included template game directory with some useful materials (`gameDirTemplate`) that you could copy to make your own game.

To start three, type `python3 three.py path/to/game/dir mapName`. `mapName` is relative to the `maps` folder in the game directory; if the map does not exist, it will be created. You can also specify a map number instead - this will look up names in [[maps.txt|Game-Directory]] (starts at 1).

## Run Mode
By default, three starts in Run Mode, which starts the game with the specified map. While the game is running the mouse will be locked in the window and hidden. Press escape to unlock and show the mouse if you would like to close the window.

Add the `-fullscreen` flag to run in fullscreen.

## Edit Mode
To start the map editor, add the `-edit` flag.

Try navigating to the root of this repository and typing `python3 three.py gameDirTemplate 1 -edit`. If a window appears with green and blue lines and some text at the bottom, it worked.

You should keep the terminal window that you used to start three open. It is used for messages and errors.

# More Information
There's a [[Tutorial|Tutorial]] to get started with the editor.

The [[Editor Interface|Editor-Interface]] page describes the user interface and keyboard shortcuts of the map editor.

The [[Scripting|Scripting]] page describes how to use Python for game scripts.

Other tutorials:
- [[Audio]]
- [[Lighting]]
- [[Sky]]
- [[Overlay]]

Things to add:
- Expand the [[Audio]] page
- Finish the [[config.ini]] page
- Ray collision tutorial
