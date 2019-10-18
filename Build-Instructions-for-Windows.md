# Prerequisites
* [https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html]("JDK 1.8")
* [https://www.eclipse.org/downloads/packages/release/2019-06/r/eclipse-ide-rcp-and-rap-developers]("Eclipse IDE for RCP")
* [https://git-scm.com/download/win](Git)
* [https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.3.9/]("Maven 3.3.9")
# Build Environment
1. Clone project (git clone https://github.com/cslunlv/MetCalc.git) //The git address should be updated
2. Import projects in Eclipse
+ [File] > [Import] > [General] > [Existing Projects into Workspace]
+ Select 5 items as below
![](https://user-images.githubusercontent.com/20448663/66965875-44db1c80-f049-11e9-952a-1f9274967459.png)
# Debug with Eclipse IDE
1. Open [com.epri.metric_calculator.product] > [com.epri.metric_calculator.product]
2. In [Overview] tab, Click [Testing] > [Launch an Eclipse application]
+ Click [Testing] > [Launch an Eclipse application in Debug mode] for running debug mode
# Build
1. Turn on command prompt
2. Go to the [workspace] > [project] > [com.epri]
3. type the "mvn clean verify" for building a project