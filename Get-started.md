# Install

## VirtualBox and VMs
> VM Is Not Real Machine

To have a perfect network configuration: 
- Open the virtual machine "Settings" in VirtualBox. 
- Go to "Network" section on the left pane.
- Select "Adapter 1" menu on right pane.0
- Check "Enable Network Adapter".
- Set "Attached to: Bridged Adapter".
- In "name", select then Network Interface connected to Internet.
- Click on "OK" button.

You can use Virtual machines in order to test easily your plugin.

## Sonar configuration
The Plug-in ICode CNES required the default Sonar configuration.

## Deploy & Run
> Deploy plugin into sonar and use it

Required:
* JDK 8 installed
* SonarQube installed
* Sonar-Scanner installed
* ICode CNES installed
* Plugin sonar-icode-cnes-plugin.jar 
* Samba (required if plugin must be upload from a remote host, like Windows 10 for example)

Samba configuration:
* Create a shared repository on the server which contains uploaded files.
* Set the new repository writeable (chmod 777 /path/of/the/new/repository)
* Add this lines at the end of samba configuration file (/etc/samba/smb.conf)
[reposhare]
    path = /path/of/the/new/repository
    browseable = Yes
    writeable = Yes
* Add a new samba user (smbpasswd -a newuser)
* Restart samba (service smb restart && service nmb restart)

Deploy plugin:
1. Copy plugin jar from /target to /opt/sonar/extensions/plugins
2. Restart sonar service: "service sonar-6.4 restart" or "sonar-6.4 restart"
3. Verify the sonar logs: tail -f /opt/sonar/sonarqube-6.4/logs/web.log

Test plugin with sonar-scanner:
1. Copy IT tests from sonar-icode-cnes-plugin/src/test/resources/it to a test directory
2. Got into the test directory and select a project sub=directory (/mnt/Share/metrics)
3. Run sonar-scanner on it: "/opt/sonar-scanner/bin/sonar-scanner" or "sonar-scanner"
4. Wait sonar-scanner message: EXECUTION SUCCESS
5. Open sonar web server page: https://localhost:9000 same project name "sonar.projectName" defined into sonar project properties file: /metrics/sonar-project.properties, 

# Prepare project

## Run ICode CNES on project

For all project source files, run:
`icode  <source_file> > ./<report_dir>/source_file.res.out>`

Where:
 - The parameter `-metric` produce global metrics output
 - The parameter `-val` produce a ICode CNES value analysis
 - The source file `<source_file.c>` shall have for extension ***.f**, ***.f77**, ***.f90** or ***.sh**
 - The sub-directory `<report_dir>` is used to store ICode CNES stdout stream
 - The ICode CNES standard output stream shall be stored into a report file with the same name as the source file and a specific extension name `res.out`

## Configure sonar-scanner 

    sonar.projectKey=fr.cnes.framac:framac-metrics-sq-scanner
    sonar.projectName=ICode :: IT Syntax :: SonarQube Scanner
    sonar.projectVersion=1.1
    # Comma-separated paths to directories with sources (required)
    sonar.sources=.
    # Tells SonarQube where the ICode CNES analysis reports are
    sonar.framac.reportsPath=oracle
    # Encoding of the source files
    sonar.sourceEncoding=UTF-8

# Slideshow

## Plug-in presentation
The first Plug-In presentation at CNES 09/01/2017:
[presentation.pdf](https://github.com/dupuisa/sonar-icode-cnes-plugin/blob/master/documentation/presentation.pdf)
