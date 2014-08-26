The application provides rename refactoring for the following elements:
* Module name
* SubModule name
* Type Definition name
* Grouping name
* Identity

The application provides also indirect rename for these elements:
* Import name (Module)
* Include name (SubModule)
* Type reference name (Type Definition)
* Uses reference name (Grouping)
* Base reference name (Identity)

To activate refactoring perform the following steps:

1. Put cursor position on the element name or the reference name
2. Select either `Refactor->Rename` main menu or `Refactor->Rename` editor context menu or press `ALT-SHIFT-R` (Alt+Cmd+R) hotkey
3. The application will highlight the element name and all occurrences in the editor
4. Specify a new element name press `enter` key

You can also invoke preview dialog by press twice `ALT-SHIT-R` hotkey or from inline context menu

![rename-refactoring-inline.png](images/m2/refactor/rename-refactoring-inline.png)

Inspect refactoring changes:
![rename-refactoring.png](images/m2/refactor/rename-refactoring.png)