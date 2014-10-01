# Repository
YANG-IDE could be installed from repository: **`http://dl.xored.com/yang/releases/`**

# Requirements
* 1. Java 1.7 or greater.
* 2. Eclipse 3.7 or greater (Eclipse 4.4 are recommended).
* 3. EMF 2.5 or greater.
* 4. EMF Compare 3.0 or greater.
* 5. GEF and Graphiti frameworks.
* 6. M2E 1.4 or greater.


## Step 1
Use Eclipse Install dialog (Help->Install new software)

* In case your Eclipse version is 4.4(Luna) or greater please continue to step 3.
* In case your Eclipse is 4.3(Kepler) or lower please continue to step 2. 

![](https://github.com/xored/yang-ide/wiki/images/install_step1.png)

## Step 2 - Configuring Eclipse. Prior to 4.4

(!) This step is required only for Eclipse version prior to Eclipse 4.4.

![](https://github.com/xored/yang-ide/wiki/images/install_step2.png)

For Eclipse 4.3(Kepler) only "Emf Compare" and "Graphiti" dependencies are required to be specified.

In opened preference dialog we need to add following repositories:
* 1. M2E - **`http://download.eclipse.org/technology/m2e/releases`**
* 2. Orbit - **`http://download.eclipse.org/tools/orbit/downloads/drops/R20140525021250/repository/`**
* 3. EMF Compare Core - **`http://download.eclipse.org/modeling/emf/compare/updates/releases/`**
* 4. Graphiti - **`http://download.eclipse.org/graphiti/updates/0.11.0`**

After all dependencies are added we could apply changes and close preference page.

# Step 3 - Selecting Yang components.

Now we can specify install location for Yang-IDE: **`http://dl.xored.com/yang/releases/`** and select all items from list.

![](https://github.com/xored/yang-ide/wiki/images/install_step1.png)

Please be sure option "Contact all update sites during install to find required software" are checked.

![](https://github.com/xored/yang-ide/wiki/images/install_contact_update_sites.png)

![](https://github.com/xored/yang-ide/wiki/images/install_step3.png)
Now clicking Next, Next Yang-IDE will be installed.

# Known issues
## Font and Diagram rendering issues.

* Under OS X with dialog font "Helvetica Neure" 11 points we see following situation on diagrams:

![](https://github.com/xored/yang-ide/wiki/images/diagram_issue.png)

This issue is relevant for Eclipse 3.7,3.8 - they use this font by default. Other Eclipse versions use different font size.

If you see same situation please increase font size to 12 or other in Eclipse->Preferences->General->Appearance->Colors and Fonts->Dialog font.

![](https://github.com/xored/yang-ide/wiki/images/font_settings.png)