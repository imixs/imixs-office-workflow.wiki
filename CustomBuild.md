# How to Create a Custom Build

_Imixs-Office-Workflow_ is a powerful and highly customizable application platform. Although _Imixs-Office-Workflow_ out can be used of the box as a standard application, it is also possible to create a so-called custom build. 
A custom build inherits all the functionality of the _Imixs-Office-Workflow_ but also provides the ability to add or customize new features. The following tutorial shows how you can setup a custom build within minutes.

## Preconditions
_Imixs-Office-Workflow_ is a Java Enterprise Application. 
You  don't have to be a Java EE developer, however, it is useful to be familiar with the concepts of Java and Java EE. 
_Imixs-Office-Workflow_ itself is running on an application server. With the help of Docker a manual installation of a Java EE application server is not required. If you go through this tutorial, the application will be deployed into a docker container. This Docker image can also be used in production environment, though, a custom configuration is recommended for most cases. 


### Checkout Sources
Although it is not absolutely necessary, it simplifies the development of a custom build, when you can have a look at the source code of _Imixs-Office-Workflow_. For this reason, we recommend the sources of which are available on GitHub to import in a suitable development environment. 


### Maven 3.x
_Imixs-Office-Workflow_ can be build with maven. It is recommended that you have installed [Apache Maven 3.0](https://maven.apache.org/) or higher. Also you should be familiar with the build concept of maven. 

## Let's get Started!
Now we can start with the custom build. As _Imixs-Office-Workflow_ is based on Maven even the custom build is created by Maven Archetype. 
 You can change the behaviour and layout of your custom build without conflicting with any updates made by the Imixs  project. Also you can easily upgrade to any new version of _Imixs-Office-Workflow_.

### Add the Imixs Maven repository
Before you can create a custom build from the imixs-office-archetype you need to add the Imixs Repository server to your maven configuration. Open your maven settings.xml ([USERHOME]/.m2/settings.xml) and add the imixs server to your default maven profile configuration section:




    ....
     ......
     <profiles>
            <profile>
                <id>default</id>
                 <repositories>          
                 <!-- Imixs Maven Repository -->
                    <repository>
                        <id>imixs-repository</id>
                        <name>Imixs Maven Repository</name>
                        <url>http://www.imixs.org/maven/</url>
                        <layout>default</layout>
                    </repository>
                </repositories>
            </profile>
        </profiles>
        <activeProfiles>
            <activeProfile>default</activeProfile>
        </activeProfiles>
    .....

Now you can create a new maven project based on the latest version of the archetype

### Creating a custom build using Eclipse

To create a new maven project from an archetype you can use the Eclipse IDE with the Maven Plugin (m2e). This Eclipse plugin provides an easy wizard to create a new maven project based on an archetype.

1. From the main menue choose 'File -> New -> other'
2. Select 'Maven -> Maven Project' and click next
3. Leave the default creation setup and click next again
4. Now search for the Imixs archetype by entering 'com.imixs.workflow'. Eclipse will search the repository for the latest archetype
5. Click next to setup your project, choose a groupID and artifactID
6. Click finish to create the project

![](http://www.imixs.org/marty/images/maven001.png)

It is also possible to create a custom build using maven command line tool. 

   mvn archetype:generate -Dfilter=imixs-office

