Yang IDE week 3 build: [yangide-m1.w1.update-site.zip](https://github.com/xored/yang-ide/wiki/builds/yangide-m1.w2.update-site.zip)

# Features included in release
* YANG files in maven dependencies
* Syntax and validation errors
* Advanced Completion:
 * `type` custom types
 * `uses` groupings
 * `import` module
 * `include` submodule
 * complete structure according to lexical rules (for example leaf after container node)
* Smart paste 
* Comment actions (toggle, block)


# Case Studies
## Maven dependencies 
1. Clone GIT repository from https://git.opendaylight.org/gerrit/p/controller.git
2. Import project **controller/opendaylight/md-sal/model/model-flow-statistics** by `Import -> Existing Maven Project` 
3. Open `src/main/yang/opendaylight-flow-statistics.yang` in YANG Editor
4. Hold `Ctrl` or `CMD` key and click on `yang-ext` in import statement - IDE opens yang-ext.yang file from dependent JAR file
5. Hold `Ctrl` or `CMD` key and click on `uses flow-statistics` statement - IDE select `flow-statistics` group in the editor
6. Click on `Link with Editor` toolbar button to automatically navigate yang file in JAR dependencies

## Syntax and validation errors
1. Find `grouping flow-statistics` statement in `opendaylight-flow-statistics.yang`
2. Change to `group ing flow-statistics`
 1. Syntax Error will be highlighted in the editor, no problem markers are created
3. Save file
 1. Problem markers with Syntax errors will be created
4. Revert changes and save again
 1. Errors will be clear

### Maven validation error
1. Create another grouping with the same name
2. M2E error will display in problems view
3. Open Error Logs view, detailed stack trace with reason of error will be displayed

## Advanced Completion
1. Put cursor position after `import` word and press completion hotkey
 1. List of available imports will be displayed
![](https://github.com/xored/yang-ide/wiki/images/ImportCompletion1.png)
![](https://github.com/xored/yang-ide/wiki/images/ImportCompletion2.png)
2. Put cursor position after `uses` word and press completion hotkey
 1. List of available grouping will be displayed
3. Put cursor position after `type` word and press completion hotkey
 1. List of available types will be displayed
4. Put cursor position after `include` word and press completion hotkey
 1. List of available submodules will be displayed
5. Put cursor position after `belongs-to` word and press completion hotkey
 1. List of available modules will be displayed
6. Put cursor position after `type` or `uses` word and press completion hotkey
 1. List of available types or groupings will be displayed (including types or groupings contained in imported modules or submodules)
7. Put cursor position to any empty space in some scoped block and press completion hotkey
 1. List of syntactically available at this position only keywords will be displayed
![](https://github.com/xored/yang-ide/wiki/images/ScopeCompletion.png)

## Smart paste
1. Copy statement (either single- or multi-line)
![](https://github.com/xored/yang-ide/wiki/images/SmartPaste1.png)
2. Put the cursor to the any position of some scope block and paste statement
3. Statement will be pasted with correct indentation
![](https://github.com/xored/yang-ide/wiki/images/SmartPaste2.png)

## Comment actions
1. `Ctrl+/` or `Source` -> `Toggle comment` to comment current line or selection with `//` 
2. `Ctrl+Shift+/` or `Source` -> `Add Block comment` to comment current selection with block comment `/**/` 
3. `Ctrl+Shift+\` or `Source` -> `Remove Block comment` to uncomment current selection
![](https://github.com/xored/yang-ide/wiki/images/Comment1.png)
![](https://github.com/xored/yang-ide/wiki/images/Comment2.png)