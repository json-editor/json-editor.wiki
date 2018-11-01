Currently, when you create or extend an editor type, the code is located in 2 (3 if it got custom validator too) files. The main editor code (editors/string.js, editors/checkbox.js etc.) and the initialization in defaults.js.
This makes it hard to create custom versions with only the editors you need/want. Wouldn't it be smarter to place both the editor code and the init/extend code in the same file (editor file)?

That way you just have to modify the Gruntfile.js to exclude the editors you don't need. (As it is now, you have to modify the Gruntfile.js AND modify defaults.js + remove files from src folder.)

The editors could then be split up in two: 
1) The essential ones like string, select, numbers etc. which are tied to the main validation function.
2) "Fancy" editors, like the Starrating, Signature etc.
