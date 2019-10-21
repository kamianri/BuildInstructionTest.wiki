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
    + Select the root directory
    + Enable the 'Search for nested project'
    + Enable the 'Copy projects into workspace' 
    + Select the 5 items as below
        + com.epri
        + com.epri.metric_calculator
        + com.epri.metric_calculator.configuration
        + com.epri.metric_calculator.feature
        + com.epri.metric_calculator.product
# Debug with Eclipse IDE
1. Open the 'com.epri.metric_calculator.product' in the project explorer
2. Open the 'com.epri.metric_calculator.product'
3. Click the [Overview] tab
4. Click the [Launch an Eclipse application in Debug mode]
5. Click the [Continue] on the Validation dialog
# How to Build
1. Open the Terminal
2. Go to the 'com.epri' project folder as below
```
cd Workspace\Project\com.epri
```
3. Enter the build command
```
mvn clean verify
```
# Troubleshooting
## Launch Error dialog is showing
1. If 'Launch Error' dialog is showing, close the Launch Error dialog
2. Go to the [Run] > [Debug Configurations]
3. Click the [Plug-ins] tab
4. Click the [Add Required Plug-ins]
5. Click the [Debug]
## Build failed
If you see 'mvn is not recognized as an internal or external command...' when trying mvn build.
Open `Control Panel` → `System and Security` → `System` → `Advanced system settings` and add a system variable `mvn install path\bin` to `Path`
## Splash window is not showing
If you can't see the 'Splash window' when trying to launch the OpenMetCalc.
1. Open the 'com.epri.metric_calculator' in the project explorer
2. Open the 'plugin.xml'
3. Click the [Extensions] tab
4. Right-click on the [org.eclipse.ui.splashHandlers]
5. New > [splashHandlerProductBinding]
6. Put in the splashId, productId as below
```
splashId : com.epri.metric_calculator.splashHandlers.interactive
productId : com.epri.metric_calculator.product
```
