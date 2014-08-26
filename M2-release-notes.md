Yang IDE M2 release build: 
* [yangide-m2.update-site.zip](https://github.com/xored/yang-ide/wiki/builds/yangide-1.1.0-m2.update-site.zip)
* Web Update Site - **`http://dl.xored.com/yang/releases`**

# Features included in release
* Yang Code Refactoring
 * Rename Refactoring
 * Inline Grouping
 * Extract Grouping
 * Change Revisiong
* Yang Model Diagram Editor

# Features
## Yang Code Refactoring
### Rename Refactoring
This refactoring allows rename Yang elements with updating all referenced elements.
![rename-refactoring-inline.png](images/m2/refactor/rename-refactoring-inline.png)
Please refer [Rename Refactoring](Refactor-Rename) to see more details.

### Inline Grouping
This refatoring allows replace `uses` block by referenced `grouping` content.
![inline-grouping.png](images/m2/refactor/inline-grouping.png)

To activate refactoring perform the following steps:

1. Put cursor position on any `uses` statement
2. Select either `Refactor->Inline Grouping` main menu or `Refactor->Inline Grouping` editor context menu or press `ALT-SHIFT-I` (`Alt+Cmd+I`) hotkey


### Extract Grouping
This refactoring allows extract selected block of elements into reusable `grouping` element
![extract-grouping.png](images/m2/refactor/extract-grouping.png)

To activate refactoring perform the following steps:

1. Select block of elements that should be extracted
2. Select either `Refactor->Extract Grouping` main menu or `Refactor->Extract Grouping` editor context menu or press `ALT-SHIFT-E` (`Alt+Cmd+E`) hotkey


### Change Revision
This refactoring allows update revision of the module and import statements in referenced modules. 
![change-revision.png](images/m2/refactor/change-revision.png)

To activate refactoring select either `Refactor->Change Revision` main menu or `Refactor->Change Revision` editor context menu

## Yang Model Diagram Editor
In this release a new type of editor are introduced. Yang Model Editor provide two view of YANG modules
