## What is Nexus Engine exactly?

A simple, light weight vertically software. Light weight because it just uses the *Spring framework* features like *beans* but it doesn't based on *Spring*. Nexus don't want to initiate the whole Spring, Nexus has special purposes because it is a vertically software. It means it has a special segment to usage. It is not a webpage, isn't a servlet or portlet. It's a service for webpages, mobile or client applications or console applications.

So, this framework contains tools to handle data regular and not-regular ways. This tool package is called as Nexus Core module. Every another module has dependency with this Core. Nexus Scheduler has dependency with the Nexus Core for example. These modules - what are not the Core module - are specialized for machine learning, crawling, searching... special things.

This module based framework has another type of modules: the applications. They are same like modules but these applications are the entry points to the module based framework. An application can be bunch of APIs what allow access to specified modules and contains pre-configured settings and data. This application can be packaged as a jar file and imported to a web-servlet or Android-app or it can be a standalone console application or Linux service.

## Hierarchy of Nexus

Take a look for the directory structure:
* **Nexus-Engine** *(The main Maven module: Nexus - it is used only for development.)*
    * **apps** *(App type Maven modules. Only one can be used - app-for-android, app-for-unix-service, app-for-my-servlet, etc.)*
        * **app1**
        * **app2**
    * **modules** *(Module type Maven modules. They can be used by apps.)*
        * **module1**
        * **module2**
    * **config** (Database and global configuration. It is possible to change it in run time, but it can be disabled by developer.)
        * **nexus.properties**
        * **nexus.example.properties**
    * **etc** (Everithing what is to neccessary to the packaged jar software.)
        * **ci** (Bash script, to generate Javadoc on Travis for example.)
        * **docs** (Specifications of Nexus Engine.)
        * **javadoc** (CSS for Nexus style Javadoc.)
