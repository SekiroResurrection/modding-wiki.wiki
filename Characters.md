# Setup
In order to access the strings of Sekiro, two requirements must be met.

1. Unpack the Sekiro `.exe` with **UXM**.
2. Have **Yapped** installed.
3. Have **Yabber** installed.

➡ **Download UXM and Yapped in the [Tools page](https://github.com/SekiroResurrection/wiki/wiki/Tools).**

# Getting started

Once Sekiro has been unpacked, your Sekiro game folder should contain several other folders, like `chr`, `cutscene`, `event`, `font`, and more.

All the character files for Sekiro are found in the `chr` folder.

Characters use several files; for their behaviors, their models, their physics, and their animations. These are all found within the same directory.

These contain four types of files: `anibnd`, `behbnd`, `chrbnd`, and `texbnd`.

`< Image of the bnd files in chr >`

Characters can and often will share a single animation file, but contain different variants for physics, models and behaviors. Think of a boss' second phase, or an enemy that can have different clothing depending on the area.

# Accessing files
*Yabber's README file contains an important and easy introduction to the software and its uses. We will not go over how to use Yabber in this documentation.*

Use `Yabber` — not `Yabber.DCX` — to decompress the `.dcx` files. This will create a new folder of the decompressed file, containing more files.

***

### `animbnd`: Animation files

**To learn more about animations, visit the [Animations page](#todo)**.

`< Image of the anibnd files in chr >`

*Currently, `.hkx` files cannot be edited using existing tools, as they do not support Sekiro's Havok version.*

***

### `behbnd`: Behavior files

`< Image of the behbnd files in chr >`

*Currently, `.hkx` files cannot be edited using existing tools, as they do not support Sekiro's Havok version.*

***

### `chrbnd`: Character files

`< Image of the chrbnd files in chr >`

*Currently, `.hkx` files cannot be edited using existing tools, as they do not support Sekiro's Havok version.*

***

### `texbnd`: Texture files

`< Image of the texbnd files in chr >`

*Currently, `.hkx` files cannot be edited using existing tools, as they do not support Sekiro's Havok version.*