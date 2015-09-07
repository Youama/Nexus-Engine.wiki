Nexus Engine can be runnable easily as a single jar file by a command prompt. *Of course, first you have to setup your development environment*. If you have an application or you just want to try one of the default applications go to the application folder. 

`cd /your_path/Nexus-Engine/apps/nexus-simple`

> You have to build the code from your current application directory because you want to build and package the production software not the whole project. The another modules the of project will be appended to your application as dependency modules.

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

After you entered the directory of the application you can run the packager, but first it can be useful to run a test:

`mvn clean test`

`mvn clean assembly:assembly`

The compiled and packaged jar file will be in the target folder of the application. The jar file will contains the Nexus Engine's core and all required modules. You can add this file to another Java project or you can run it from console by the following command:

`java -jar your-app.jar`