# Realized Features
* YANG files in maven dependencies
* Syntax and validation errors
* Advanced Completion:
 * `type` custom types
 * `uses` groupings
 * `import` module
 * `include` submodule
* Smart paste 
* Comment actions (toggle, block)

# Case Studies
## Maven dependencies 
1. Clone GIT repository from https://git.opendaylight.org/gerrit/p/controller.git
2. Import project **controller/opendaylight/md-sal/model/model-flow-statistics** by `Import -> Existing Maven Project` 
3. Open `src/main/yang/opendaylight-flow-statistics.yang` in YANG Editor
4. Hold `Ctrl` or `CMD` key and click on `yang-ext` in import statement - IDE opens yang-ext.yang file from dependent JAR file
5. Hold `Ctrl` or `CMD` key and click on `uses flow-statistics` statement - IDE select `flow-statistics` group in the editor

 
 

 