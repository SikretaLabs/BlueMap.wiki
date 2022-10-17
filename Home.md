Welcome to the BlueMap wiki!

The BlueMap is an interactive tool for identifying IAM misconfigurations, information gathering, abuse of managed identities, detection of useful permissions, and much more. All are in interactive mode without ANY third-party dependencies (such as AzModule or Azure Powershell), so the tool leaves a minimum footprint on your customer's network.

### Installtion & Get BlueMap

Install and run the tool by cloning the master branch as follows:
 
`git clone --depth 1 https://github.com/SikretaLabs/BlueMap/BlueMap.git BlueMap`

Then run the script:

`python bluemap.py`

Please notice that BlueMap requires Python 3.x and above.

### Features

* Automatic generation tokens via Az Module (only if installed on the target machine) and token parser
* Support automatic exploitation for Reading Vaults Secrets, Misconfigured Service Principal, Elevate Access, and utilities to support attack paths for Reader/Global Reader, Contributor, and Global Admin.
* Built-in interactive mode for most of the exploits (aka "models" or "techniques")
* Integrated Permissions and Privileges analysis aims for the detection of shadow admins and shadow permissions during the engagement
* Minimal footprint on the network as there are no third-party dependencies of PowerShell modules (except the Automatic generation tokens feature)
* Support data gathering capabilities in different modules via Runbook, App Service Deployments, ARM templates, Users, and more.

### ToDo

- Adding more support for ACR
- Complete MITRE report generation
- Add persistent models for Owner and Contributor stages
- Add built-in exploits libraries/shells

If you have any ideas for new functionality or updates to BlueMap. Contact [Maor Tal](mailto:maor@sikreta.com).