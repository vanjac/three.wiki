`config.ini` is a file in the [[Game Directory]] used for game settings. It follows the structure of [Python configparser files](https://docs.python.org/3/library/configparser.html#supported-ini-file-structure). Sections are separated by `[section]` headers, and key/value entries are written as `key=value`. The included `gameDirTemplate` has a basic config.ini file for reference.

## [camera] section
- `fov`: The FOV of the camera, in degrees
- `nearclip`: The distance of the near clip plane
- `farclip`: The distance of the far clip plane

## [buttons] section
This section is for mapping specific keyboard/mouse buttons to game controls. The key names can be anything, and correspond to keys in `world.buttonInputs`. The values are python expressions. Here are some examples:
- `none`
- `mouse_left`
- `mouse_middle`
- `mouse_right`
- `right`: Arrow key
- `key('q')`
- `key('\n')`: Enter
- `key('\b')`: Backspace or delete
- `key('\t')`: Tab
- `key('w') | up`: W or Up Arrow

## [axes] section
Axes (in this case the plural of axis, not axe) are used for continuous numerical input. This section has the same structure as the buttons section. Key names here correspond to keys in `world.axisInputs`. Some examples:
- `none`
- `-1.23`: Always a constant value
- `mouse_x`
- `mouse_y`
- `mouse_x * 0.5`
- `ButtonAxis(key('q'))`: 0 when pressed, 1 when released
- `ButtonAxis(key('q'), 5, 10)`: 10 when pressed, 5 when released
- `ButtonAxis(nameOfButton)`
- `ButtonAxis(key('d')) - ButtonAxis(key('a'))`: 1 when D is pressed, -1 when A is pressed