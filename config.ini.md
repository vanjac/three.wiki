`config.ini` is a file in the [[Game Directory]] used for game settings. It follows the structure of [Python configparser files](https://docs.python.org/3/library/configparser.html#supported-ini-file-structure). Sections are separated by `[section]` headers, and key/value entries are written as `key=value`. The included `gameDirTemplate` has a basic config.ini file for reference.

## [camera] section
- `fov`: The FOV of the camera, in degrees
- `nearclip`: The distance of the near clip plane
- `farclip`: The distance of the far clip plane

## [buttons] section
This section is for mapping specific keyboard/mouse buttons to game controls. The key names can be anything, and correspond to keys in `world.buttonInputs`. The values are python expressions. Here are some examples:
- `mouse_left`
- `mouse_middle`
- `mouse_right`
- `key('q')

## [axes] section
TODO