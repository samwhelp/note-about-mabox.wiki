
# Keybind / System Control

## restart openbox

* [config snippet](https://github.com/samwhelp/note-about-mabox/blob/gh-pages/_demo/project/mabox-adjustment/asset/overlay/etc/skel/.config/openbox/share/gen/openbox-gen-rc/Section/Keybind/SystemExit.php#L55-L62)

| Keybind           | Action        | Command             |
| ----------------- | ------------ | -------------------- |
| `Alt + Shift + c`  | Reconfigure openbox | `Reconfigure` (openbox) |
| `Alt + Ctrl + c`  | Restart openbox | `Restart` (openbox) |


## exit

* [config snippet](https://github.com/samwhelp/note-about-mabox/blob/gh-pages/_demo/project/mabox-adjustment/asset/overlay/etc/skel/.config/openbox/share/gen/openbox-gen-rc/Section/Keybind/SystemExit.php#L42-L52)

| Keybind           | Action        | Command             |
| ----------------- | ------------ | -------------------- |
| `Alt + Shift + x`  | show `Exit Menu` | `mb-jgtools mblogout` |
| `Alt + Ctrl + Delete`  | show `Exit Menu` | `mb-jgtools mblogout` |


## screen lock

* [config snippet](https://github.com/samwhelp/note-about-mabox/blob/gh-pages/_demo/project/mabox-adjustment/asset/overlay/etc/skel/.config/openbox/share/gen/openbox-gen-rc/Section/Keybind/SystemExit.php#L4-L14)

| Keybind           | Action        | Command             |
| ----------------- | ------------ | -------------------- |
| `Alt + Shift + z`  | lock screen | `mbscreenlocker` |
| `Alt + Ctrl + z`  | show `screen lock menu` | `jglockscreen -s` |


## toggle show desktop

* [config snippet](https://github.com/samwhelp/note-about-mabox/tree/gh-pages/_demo/project/mabox-adjustment/asset/overlay/etc/skel/.config/openbox/share/gen/openbox-gen-rc/Section/Keybind/SystemToggleShowDesktop.php#L3-L5)

| Keybind           | Action        | Command             |
| ----------------- | ------------ | -------------------- |
| `Win + d`  | toggle thow desktop | `ToggleShowDesktop` (openbox) |

> on desktop，mouse left click, toggle show desktop
