## BlueMap Basics

### Non-Interactive vs. Interactive

BlueMap uses two diffrent interfaces:
1. Non-Interactive
2. Interactive Mode

The Non-Interactive mode is used for token manipulation and user context evaluation (i.e. whoami commands), and it also refers to the auto-exploit method, therfore no user interaction is required, and the exploitation is done behind the scenes. However, the interactive way is mainly for running different exploits. In contrast, some exploits execute automatically, while others may ask for future details about the target (i.e. which resource the exploit should run?).

List of the available commands and their context:

|    TYPE   | Level |    EXPLOIT    | MODE  |    
|-----------|-------|---------------|-------|
| Information Gathering       |  Reader,Global Reader | Reader/ListAllUsers     |   Non-Interactive | 
| Information Gathering     |   Reader,Global Reader | Reader/ExposedAppServiceApps   |   Non-Interactive | 
| Information Gathering       |   Reader,Global Reader | Reader/ListAllAzureContainerRegistry      |   Non-Interactive | 
| Information Gathering       |   Reader,Global Reader | Reader/ListAutomationAccounts        |   Non-Interactive |
| Discovery |   Reader,Global Reader | Reader/DumpAllRunBooks       |   Interactive |
| Information Gathering |   Reader,Global Reader | Reader/ListAllRunBooks   |   Non-Interactive | 
| Information Gathering |   Reader,Global Reader | Reader/ListAllVaults      |   Non-Interactive |
| Information Gathering   |   Reader,Global Reader | Reader/ListAppServiceSites |   Non-Interactive | 
| Information Gathering       |   Reader,Global Reader | Reader/ListVirtualMachines  |   Non-Interactive | 
| Information Gathering |   Reader,Global Reader | Reader/ListAllStorageAccounts    |   Non-Interactive |
| Discovery |   Reader,Global Reader | Reader/ARMTemplatesDisclosure    |   Non-Interactive |
| Information Gathering |   Reader,Global Reader | Reader/ListServicePrincipal    |   Non-Interactive |
| Discovery |   Reader,Global Reader | Reader/abuseServicePrincipals    |   Interactive |
| Information Gathering |   Contributor| Contributor/ListACRCredentials    |   Non-Interactive |
| Discovery |   Contributor| Contributor/ReadVaultSecret    |   Interactive |
| RCE |   Contributor| Contributor/RunCommandVM    |   Interactive |
| Lateral Movement |   Contributor| Contributor/VMExtensionResetPwd    |   Interactive |
| RCE |   Contributor| Contributor/VMExtensionExecution    |   Interactive |
| Information Gathering |   Contributor| Contributor/VMDiskExport    |   Interactive |
| Discovery |   Contributor| Contributor/DumpWebAppPublishProfile    |   Non-Interactive|
| Lateral Movement |   GlobalAdministrator| GlobalAdministrator/elevateAccess    |   Interactive |

### Supported Exploits

# Scenario 1: Automatic Token Generation (via local Az module)
![](https://github.com/SikretaLabs/BlueMap/blob/master/docs/images/get_token.gif)

Scenario 3: Built-in human permissions and privileges scanner
![](https://github.com/SikretaLabs/BlueMap/blob/master/docs/images/privs_model.gif)

Scenario 2: Running exploit (aka "model" or "technique") with few clicks