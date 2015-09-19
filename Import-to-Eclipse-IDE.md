Nexus Engine is a standard multiple Maven module project, so it can be installed easily in case of the most of the IDEs like Eclipse. First, download and install the Eclipse IDE EE *(Eclipse IDE for Java EE Developers)* from www.eclipse.org.

Start your Eclipse and click on the **File** -> **Import** menu. Choose the **Existing Maven Project** from the **Maven** group.

![Import Nexus Engine to Eclipse](https://raw.githubusercontent.com/Youama/nexus-engine-resources/wiki/import_nexus_1.png)

Browse the root directory of the Nexus-Engine project what you had cloned before. Click on **Select all** then **Finish** button.

![Import Nexus Engine to Eclipse](https://raw.githubusercontent.com/Youama/nexus-engine-resources/wiki/import_nexus_2.png)

Now, your project has been imported. It's not necessary but useful to change the view of the project in the left bar. You can see there are modules and applications and the main Nexus module are on the same level and there are hidden files what are shouldn't be hidden. May it confuse you. So let's change it.

![Import Nexus Engine to Eclipse](https://raw.githubusercontent.com/Youama/nexus-engine-resources/wiki/import_nexus_3.png)

Click on the **arrow** in the **Project Explorer**. In the **Projects Presentation**, switch the option from **Flat** to **Hierarchical**.

![Import Nexus Engine to Eclipse](https://raw.githubusercontent.com/Youama/nexus-engine-resources/wiki/import_nexus_4.png)

Sometimes Eclipse can not see the Maven module classes or any packages. In this case, you should rebuild the Eclipse class path loader/mapper from the Nexus-Engine's root directory by the following command:

```
mvn eclipse:eclipse
```

It's all. These are the basics of the setup Nexus as a multiple Maven module. To run tests and build it's   better to use command prompt/terminal.