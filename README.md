# Evergreen House

An illustrated gingerbread Advent calendar with a handpicked GIPHY animation behind each of its 25 doors. Open index.html for a local preview. The GIFs load from GIPHY when an unlocked door opens.

## [Advent Calendar](https://soboscott.github.io/Evergreen-House/)

## GitHub Pages

Upload the extracted contents to the root of a GitHub repository. Under Settings → Pages, choose Deploy from a branch, select your branch and /(root), then save.

## Reuse the calendar each year

Doors open at midnight on the visitor’s device and stay available afterward. Change `const year = 2026;` near the top of [`calendar.js`](calendar.js) to `const year = 2027;` for next Christmas. That one number updates the December heading and all 25 unlock dates.

To change a GIF, edit its numbered entry in `gifByDoor` in `calendar.js`. For a media URL ending in /ID/giphy.gif, use the ID immediately before giphy.gif.

