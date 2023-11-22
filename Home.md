##4 Windows Java Installation ##

***

##Windows Setup

###check if Java is installed on your device.

1.Open command prompt from the Search bar
> i. Type in the search bar cmd or command prompt.
> ii. Select run as administrator.

1)b. Open command prompt using 🪟 + r
> i. Type cmd into the search bar that appears.
> ii. select enter for user privilege.
> ii.b. select ctrl + shift + enter for admin privilege.

2. Checking Java version
> i. Type **Java --version** 
###vvThe image below should appear vv
![Java Commands response](https://i.imgur.com/IbC0RF1.png)

###If no response is indicated Go to Java's site and install Java and run it on your device.
[Java Site](https://www.java.com/en/)

***

##Download and Setup of Java JDK (Java Development Kit)

1. Download the Java JDK
-->[JAVA JDK](https://www.oracle.com/java/technologies/downloads/#jdk21-windows)

2. When installing the JDK, place it into the JAVA directory on your device for ease of setup.

3. Setting up the JDK
> i. In Settings go into System.
> ii. In System go into About
> iii. In About, under Device Specifics. Select **Advanced System Settings**
> iv. A window similar to the one below will appear. Select **Environment variables**

> v. 
>![System Properties](https://i.imgur.com/q4YFMUM.png)

> vi. A table Titled Environment Variables will appear, containing Two Tabulated Dialog boxes.

> > i. ###User Variable

> > ![User Variable](https://i.imgur.com/DcbSKX2.png)

> > ii. ###System Variable

> > ![System Variable](https://i.imgur.com/qhrqzW0.png)

> vii. In System Variable, Select new
> > i. Copy the JDK path where it was previously installed and paste it into the **Variable Value**

> > ii. Name the Variable **JAVA_HOME**

> > iii. Select **Ok** to save the information

> viii. In User Variable, Select **PATH**
> > i. A tabulated Dialogue box will appear

> > ii. Select **New**

> > iii. Type in Dialogue box **%JAVA_HOME%\bin**

> > ![PATH](https://i.imgur.com/dAUFkSH.png)

> > iV. Select **Ok**

> xi. Restart your Windows device 

> x. Open the command prompt as indicated previously.

> > i. Run the command for checking the JAVA version --> **JAVA --version**

> > ii. Run the command to check the jdk PATH -- **ECHO %JAVA_HOME%**

> ![JDK Command](https://i.imgur.com/PIE1JvF.png)


***







