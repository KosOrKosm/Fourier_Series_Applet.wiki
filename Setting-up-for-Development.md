This guide will help you to set up your computer to contribute to the project.

# Prerequistes

### 1. Java
Download and install an appropriate Java installation for your OS.
[Download Link](https://www.java.com/en/download/)

### 2. IntelliJ
Download and install IntelliJ Idea.
[Download Link](https://www.jetbrains.com/idea/)
<br>**_NOTE: You may use any development environment. However, this project and this guide will assume you are using IntelliJ Idea_**



# Setup Procedure

### 1. Clone the Project
You will need to clone the project in order to begin development. To clone the project into IntelliJ, [follow this guide.](https://www.jetbrains.com/help/idea/set-up-a-git-repository.html#clone-repo)

### 2. Test Build Script
This project uses Ant to compile the Java source code and build the JAR. 
Before beginning development, you should verify you can build the project.<br><br>

<p align="center">
Locate the "Ant" tab in IntelliJ. It may be present on the sidebar of the editor.<br>
<img src="https://user-images.githubusercontent.com/46112489/164110954-b1f5272c-d22c-482e-b151-c9cd69408e4e.png">

</p><br>

<p align="center">
If the button is not present on the sidebar, you can use the Help dialogue to open it.<br>
<img src="https://user-images.githubusercontent.com/46112489/164111080-7e044713-ac89-4b03-be96-160c0d5bd37f.png"><br>
<img src="https://user-images.githubusercontent.com/46112489/164111157-c9417628-7e42-43b6-bc5b-3f2555b545e7.png">

</p><br>

<p align="center">
To add the project's build script, click the + button and locate the build.xml file in the root of the project. Select it and hit OK. You should now be able to see the build configurations of the project.<br>
<img src="https://user-images.githubusercontent.com/46112489/164112574-edde0d4a-bc61-4d08-ab0c-84ad25ef8c19.png"><br>
<img src="https://user-images.githubusercontent.com/46112489/164113130-7f5788dc-ae24-46ae-aeb0-d1c64134270f.png">

</p><br>

<p align="center">
To test the build script, run the "build-jar" task by double-clicking it. <br>
If the build is successful, you should be able to find and execute the Jar file in a jars/ directory at the root of the project. <br>
<img src="https://user-images.githubusercontent.com/46112489/164111480-0da65d8c-143b-46f5-83b0-756e4ae14098.png">

</p><br>

It is also recommended to run the JAR file and verify the program executes without exceptions or errors. Many runtime errors can occur which will not be caught by the compiler, but can be easily located by a developer running the JAR.
<br><br>


