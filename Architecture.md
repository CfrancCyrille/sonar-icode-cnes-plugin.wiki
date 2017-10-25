# Overview of Sonar Plug-in ICode CNES architecture

# Packages
## fr.cnes.sonarqube.plugins.icode
Defined all plug-in elements. These elements extends Sonar and add to it:
* languages: Specific Plug-in language
* measures: Metrics and computed measures definitions
* report: Parse a ICode CNES output report
* rules: ICode CNES rules definition
* sensor: Sensor executed by sonar-scanner into ICode CNES projects
* settings: Plug-in preferences

## fr.cnes.sonarqube.plugins.icode.languages
Define a new specific language used to:
* Aggregate ICode CNES Metrics and Rules
* Allow Sonar administrator to edit the plug-in preferences
Define a default Quality Profile.

## fr.cnes.sonarqube.plugins.icode.measures
Define Metrics and computed measures.

## fr.cnes.sonarqube.plugins.icode.report
ICode CNES output report parser and ICode CNES sensor interfaces.

## fr.cnes.sonarqube.plugins.icode.rules
Define all ICode CNES rules.

## fr.cnes.sonarqube.plugins.icode.sensor
Define how to read ICode CNES output report and produce measures and issues.

## fr.cnes.sonarqube.plugins.icode.settings
Define plugin preferences.