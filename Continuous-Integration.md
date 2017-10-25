# Continuous Integration

##Configure Travis badge

Travis badge: [![Build Status](https://travis-ci.org/CfrancCyrille/sonar-icode-cnes-plugin.svg?branch=master)](https://travis-ci.org/CfrancCyrille/sonar-icode-cnes-plugin)

Travis allow you to add a Travis build badge easily:
 1. Select your plugin into Travis
 2. Left click on the Project badge
 3. Copy the URL and past it into braces after '[![Build Status]' badge definition
 4. Close the badge definition and add a link to the Travis project

## Configure SonarCloud badge

SonarCloud badge: [![SonarQube](https://sonarcloud.io/api/badges/gate?key=fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin)](https://sonarcloud.io/dashboard?id=fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin)

SonarCloud allow you to add a Quality Gate status badge easily:
1. Select your project into SonarCloud
2. Edit the SonarCloud project URL and copy id parameter: 'https://sonarcloud.io/dashboard?id=fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin'
3. Start the badge definition: '[![SonarQube](https://sonarcloud.io/api/badges/gate?key='
4. Path the id parameter value: 'fr.cnes.sonarqube.plugins%3Asonar-icode-cnes-plugin')]
 4. Close the badge definition: ')]' and add the link to the SonarCloud  project

> Written with [StackEdit](https://stackedit.io/).