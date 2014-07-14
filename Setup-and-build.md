# Requirements
* Eclipse SDK 3.7 or above (prefer the latest [Eclipse 4.4](http://download.eclipse.org/eclipse/downloads/drops4/R-4.4-201406061215/))
* [Java SE Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) 
* [Apache Maven 3](http://maven.apache.org/download.cgi)
* [Git](http://git-scm.com/)

# Clone the project
Using a git client clone the project by the following command:
`$ git clone git@github.com:xored/yang-ide.git`

# Import the projects into Eclipse
* Open Eclipse IDE
* Select `File->Import...` main menu
* Select `Existing Project into Workspace`
* Select root directory to `yang-ide`
* Check all eclipse projects from the following locations:
  * yang-ide/plugins
  * yang-ide/features
  * yang-ide/product/target-platform

# Configure Eclipse

## Set Target Platform
Navigate to the project `target-platform`, open `com.cisco.yangide.target-platform.target`, after Eclipse will resolve all dependencies click on "Set as Target Platform" 

## Set Code Style
* Select `Windows->Preferences` in the main menu
* Navigate to `Java->Code Style->Formatter` section
* Click `Import...` and select `yang-ide\product\codeformatter.xml` file
* Navigate `Java->Code Style->Code Templates` section
* Click `Import...` and select `yang-ide\product\codetemplates.xml` file
* Close the preferences 

# Build the Project by Maven
* Open command line
* Navigate to root directory of the project (eg `yang-ide`)
* Execute `mvn package` console command
* The result of the build will be placed in `yang-ide/product/update-site/target/repository`

# Run YANG IDE from Eclipse Development Environment
* Select `Run->Run Configuration...` in the main menu
* Create a new eclipse application under the category `Eclipse Application`
* Click `Run` button




 

