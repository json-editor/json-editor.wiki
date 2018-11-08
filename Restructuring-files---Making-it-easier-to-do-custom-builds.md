> Currently, when you create or extend an editor type, the code is located in 2 (3 if it got custom validator too) files. The main editor code (editors/string.js, editors/checkbox.js etc.) and the initialization in defaults.js.
> This makes it hard to create custom versions with only the editors you need/want. Wouldn't it be smarter to place both the editor code and the init/extend code in the same file (editor file)?

> That way you just have to modify the Gruntfile.js to exclude the editors you don't need. (As it is now, you have to modify the Gruntfile.js AND modify defaults.js + remove files from src folder.)

> The editors could then be split up in two: 
> 1) The essential ones like string, select, numbers etc. which are tied to the main validation function.
> 2) "Fancy" editors, like the Starrating, Signature etc.


***


## Building a custom version.

You can build a custom version of the JSON-Editor with only the components you need in order to keep th file as small as possible for your project.

### Excluding Themes:
Just remove the themes you don't need/use from the **src/themes/** folder before building the dist files.

### Excluding Templates:
Just remove the template engines you don't need/use from the **src/templates/** folder before building the dist files.

### Excluding Iconlibs:
Just remove the Icon libraries you don't use from the **src/iconlibs/** folder before building the dist files.

### Excluding Editors:
> * This part will require changes in the editor files so that each editor contains the initialization code (and maybe also validators?)
> * Also requires changes in the Gruntfile.js, so that each editor is not referenced directly by name.

Just remove the editors you don't need/use from the **src/editors/additional/** folder before building the dist files.<br>
_Editors are divided into two sections: "core" and "additional". Only the "additional" editors can be excluded as the "core" editors are mandatory._
