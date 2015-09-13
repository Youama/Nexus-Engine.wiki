Nexus Engine built by Maven 3 what is a package manager for Java. There are some regular and useful commands what can help in Nexus Engine development.

First, all maven command can run by stand alone:

`mvn clean test`

Or, it can run by a bash script what is part of the Nexus Engine project. This bash script does the same things like the *mvn* command but it colorizes the console output:

`bash maven.sh clean test`

When you already downloaded the project you can install, test, build and package the project.

The following command will build and install the whole project, all of the modules and applications:

`cd /your_path/Nexus-Engine`

`mvn clean install`

This will build and test the whole project (this command also runs when a commit accepted on the Master branch by *Travis-CI* continuous integration tool for *build pass* test):

`cd /your_path/Nexus-Engine`

`mvn clean test -B`

When you don't modify the whole project but one module or app, it can be faster test or install from the module or app directory:

`cd /your_path/Nexus-Engine/apps/nexus-newapp`

`mvn clean install`

`mvn clean test -B`

The packaging is easy:
* You never make package from the project (the main parent Maven module - *your_path/Nexus-Engine*).
* You never make package from any module *- your_path/Nexus-Engine/modules -* because modules are kind helpers or libraries not standalone applications or softwares.
* **You make packages from applications *- your_path/Nexus-Engine/apps. * **

`cd /your_path/Nexus-Engine/apps/nexus-anyapp`

`mvn clean assembly:assembly`

When the master branch of the project gets any code the automation tools publish a new version of the Javadoc of the project. You can do it by yourself in your local machine, but your Javadoc never will be in version control. It will be on your local machine in the */your_path/Nexus-Engine/javadoc* directory.

`cd /your_path/Nexus-Engine`

`mvn javadoc:javadoc`