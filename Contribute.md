# Checkout and build

## Requirements

Required:
* JDK 8 insatlled
* Eclipse installed
* ICode CNES installed

## Install development environment

Import Sonar plugin Github project into Eclipse:
1. Import Project From Github
1. Then import general project
1. Convert this project into Maven project if not...
1. Ensure your Eclipse use the right JDK (Perefences/Java/Installed JREs)

Make your plugin and deploy into sonar:
1. On project, right click:"Run As/Maven install"

**Warning**: If command Maven install failed with the message error: "No compiler is provided in this environment. Perhaps you are running on a JRE rather than a JDK?", follow this steps:
* On your Eclipse IDE, go into Window > Preferences > Java > Installed JREs > and check your installed JREs. You should have an entry with a JDK there. 
* Select the Execution Env as show below. Click OK
