## Steps to contribute
1. Clone repository
2. Pull latest from master (git checkout master; git pull)
3. Create new feature branch from master
4. Make edits
   1. Do not edit MM-DynamicWeather.js file directly, make all edits in TypeScript files
   2. Run `tsc` in a window terminal in the MMM-DynamicWeather directory.
   3. Copy files over to MagicMirror installation via FTP such as FileZilla. Folder is under `MaggicMirror/modules/MMM-DynamicWeather`
   4. Run a terminal in the MagicMirror folder on the installation computer. I use ssh in git bash window. Run `npm start` to run the app or `npm start dev` to run the app with DevTools opened.
6. Push changes and create pull request
7. Verify code actions run successfully and fix promptly
8. Link to any issues and update interested users
9. Update ChangeLog.md and Readme.md
10. Create a new version tag

## Notes about this module
* This module is supposed to be heavily configurable, allowing anyone to add their own custom effects or use some default animations for weather. Please continue to support this idea with any change.
* The `getDom()` and `updateDom()` have limitations. `getDom()` will be called when the module needs to be displayed and should return all the html to add to the module. All HTML content should be wrapped inside the parent `<div>` the wrapper object. `updateDom()` will redraw the _entire_ content and reset _any_ timers.

## Helpful links<br>
[Documentation](https://docs.magicmirror.builders/development/introduction.html)<br>
[Forums](https://forum.magicmirror.builders/)<br>
[TypeScript](https://www.typescriptlang.org/)