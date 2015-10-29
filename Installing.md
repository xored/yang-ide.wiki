# Repository
YANG-IDE could be installed from repository: **`http://dl.xored.com/yang/releases/`**

# Requirements
* 1. Java 1.7 or greater.
* 2. Eclipse 4.4 or greater (Eclipse 4.4 are recommended).
* 3. EMF 2.10 or greater.
* 4. EMF Compare
* 5. GEF and Graphiti frameworks.
* 6. M2E 1.6 or greater.


## Step 1
Use Eclipse Install dialog (Help->Install new software)

![](https://github.com/xored/yang-ide/wiki/images/install_step1.png)

# Step 2 - Selecting Yang components.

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