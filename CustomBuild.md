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


