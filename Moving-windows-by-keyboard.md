Win+Array: Move the active window based on other visible windows. This allows for fast window alignment.

Shift+Win+Array: Move the left-up corner of the active window.

Alt+Win+Array: Move the right-bottom corner of the active window.

Ctrl+Win+Array: Dock the active window

Alt+F9: Minimize the active window

Alt+F10: Toggle maximize the active window

Win+Home: Move the current window to 0,0 in primary display.

For Windows 8 users, because of UAC, the script cannot move windows with a higher privilege. However, if you start the script with a elevated privilege, keep in mind that all the programs (example: cmd) started by the script are also running with the elevated privilege.

---
Implemented in `ahk-scripts\common.ahi` and `ahk-scripts\move-window.ahk`