# Welcome to the JADE-HelloWorldAgent wiki!

## Instructions
Please follow the instructions to run HelloWorld example using JADE.
1. Make sure you have [JDK (Java Development Kit)](https://www.oracle.com/technetwork/java/javase/downloads/index.html) Installed in your system and have the [path variables](https://introcs.cs.princeton.edu/java/15inout/windows-cmd.html) set.
2. Go to [JADE](http://jade.tilab.com/download/jade/license/jade-download/) website download folder.
3. Download jadeBin for jar files.
4. If you are using the command line for running JADE then please set [class path](https://www.emse.fr/~boissier/enseignement/maop11/practical/getting-started.html) for the jade.jar file that you have already downloaded.
5. Next to run the HelloWorld Example download the [HelloWorldAgent.java](https://github.com/nauyan/JADE-HelloWorldAgent/blob/master/HelloWorldAgent.java) file.
6. To run the HelloWorldAgent file from Command Line just type the following command in the cmd:

   `java jade.Boot -gui [Agent Name]:pkg.HelloWorldAgent`

7. To run code in an IDE. You should create a simple java project. The only thing that needs to be changed is the run configurations. The Main Class should be set to `jade.Boot` and the program arguments should be set to: `-gui [Agent Name]:pkg.HelloWorldAgent`.

