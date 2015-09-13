Nexus Engine can be runnable easily as a single jar file by a command prompt. *Of course, first you have to setup your development environment*. If you have an application or you just want to try one of the default applications go to the project's main folder and test the project.

`cd /your_path/Nexus-Engine`

`mvn clean test -B`

The *clean test -B* removes all previously files from the *target folder* and rebuilds the software from the scratch with tests. When you modify any code in the project you should run this maven command. If your modifications have effect to multiple modules or applications the best is run this command from the root of the project. If only one module or application have changed by your modification you can run this command (you know - *clean test -B*) from that module or app folder. If you want you can use the *install* instead of *test -B*:

`mvn clean install`

Now, you have a built and probably working code base. The next one is to packaging a jar file *the software*. Don't forget you never should package a module or the project, you have to package a single application (this application will contain the modules what are required to your app). So, go to your application folder: 

`cd /your_path/Nexus-Engine/apps/nexus-simple`

> You have to build the code from your current application directory because you want to build and package the production software not the whole project. The another modules of the project will be appended to your application as dependency modules.

The following code represents how should looks like a regular build configuration in the POM file of the app. 
https://github.com/Youama/Nexus-Engine/blob/master/apps/nexus-simple/pom.xml

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.3</version>
            <configuration>
                <source>1.7</source>
                <target>1.7</target>
            </configuration>
        </plugin>
        <plugin>
            <artifactId>maven-assembly-plugin</artifactId>
            <version>2.5.5</version>
            <configuration>
                <appendAssemblyId>false</appendAssemblyId>
                <descriptorRefs>
                    <descriptorRef>jar-with-dependencies</descriptorRef>
                </descriptorRefs>
                <archive>
                    <manifest>
                        <mainClass>com.youama.nexus.simple.Simple</mainClass>
                    </manifest>
                </archive>
            </configuration>
        </plugin>
        <plugin>
            <artifactId>maven-resources-plugin</artifactId>
            <version>2.6</version>
            <executions>
                <execution>
                    <id>copy-resources-1</id>
                    <phase>validate</phase>
                    <goals>
                        <goal>copy-resources</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>${user.home}/.m2/config</outputDirectory>
                        <resources>
                            <resource>
                                <directory>../../config</directory>
                                <filtering>true</filtering>
                            </resource>
                        </resources>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

After you entered the directory of the application you can run the packager:

`mvn clean assembly:assembly`

The compiled and packaged jar file will be in the target folder of the application. The jar file will contains the Nexus Engine's core and all required modules. You can add this file to another Java project (Android, Web, or Linux service) or you can run it from console by the following command:

`java -jar your-app.jar`