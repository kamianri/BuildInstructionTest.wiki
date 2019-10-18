# Prerequisites
* [JDK 1.8](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* [Eclipse IDE for RCP](https://www.eclipse.org/downloads/packages/release/2019-06/r/eclipse-ide-rcp-and-rap-developers)
* [Git](https://git-scm.com/download/win)
* [Maven 3.3.9](https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.3.9/)
# Build Environment
1. Clone project 
```
git clone https://github.com/cslunlv/MetCalc.git //The git address should be changed
```
2. Import projects in Eclipse
    + [File] > [Import] > [General] > [Existing Projects into Workspace]
    + Select 5 items as below
        + com.epri
        + com.epri.metric_calculator
        + com.epri.metric_calculator.configuration
        + com.epri.metric_calculator.feature
        + com.epri.metric_calculator.product
    ![](https://user-images.githubusercontent.com/20448663/66965875-44db1c80-f049-11e9-952a-1f9274967459.png)
# Debug with Eclipse IDE
1. Open [com.epri.metric_calculator.product] > [com.epri.metric_calculator.product]
2. In [Overview] tab, Click [Testing] > [Launch an Eclipse application]
+ Click [Testing] > [Launch an Eclipse application in Debug mode] for running debug mode
# How to Build
```
cd Workspace\Project\com.epri
mvn clean verify
```