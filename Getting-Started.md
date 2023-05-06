## BlueMap Basics

## Non-Interactive vs. Interactive

BlueMap uses two diffrent interfaces:
1. Non-Interactive
2. Interactive Mode

The Non-Interactive mode is used for token manipulation and user context evaluation (i.e. whoami commands), and it also refers to the auto-exploit method. Therefore no user interaction is required, and the exploitation is done behind the scenes. However, the interactive way is mainly for running different exploits. In contrast, some exploits execute automatically, while others may ask for future details about the target (i.e. which resource the exploit should run?).

### List of the available exploits:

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
| Phising       |  None | External/DeviceCodePhising     |   Non-Interactive | 
| Phising     |   None | External/DeviceCodePhising/Monitor   |   Non-Interactive | 

## Intrusive Actions

While most BlueMap has no third-party dependencies, some exploits might be noisy in the network as they perform actions such as opening/reading/modifying local files. Also, the auto-generation token method (Token/GenToken) uses an underlying Az Model, which may lead to flagging the tool. 

List of the available intrusive commands:

|    TYPE   | Level |    EXPLOIT    | MODE  |    
|-----------|-------|---------------|-------|
| Discovery |   Reader,Global Reader | Reader/DumpAllRunBooks       |   Interactive |

## Local Commands

Local commands are used for the current user context. When you load or generate tokens with BlueMap, several commands act like utilities during the engagement. For example, consider the following command used for verifying token user and scopes:

```
$ bluemap >> whoami
vulnerable.cloud\contributoruser
$ bluemap >> scopes
Enabled Scope(s): Graph enabled | Azure RABC enabled | Vault enabled\n
$ bluemap >>
```

### List of local commands:

|    Command   | Description |
|-----------|-------|
| whoami |   Display connected user |
| scopes |   Display JWT scopes (supported: Graph, Management and Vault Only) |
| get_subs / subs |   Retrieve List of Subscriptions |
| set_target / sts |   Set Subscription as current target |
| get_target |  Display current subscription target |
| get_resources / get_res |   Get subscription's resources |
| privs |   Get Current User Privileges |
| perms |   Get Current User Permissions |
| autorecon | Do automated recon about current target |
| shadowacc | Check for shadow users within target |
| iam_scan | Run both privs+perms on current user|
| showtoken |   Display Current JWT Token stored |
| deltoken |   Reset Current JWT Token stored |
| exploits | List supported exploits |
| use <exploit> |   Use specific exploit |
| run |   Run current specific exploit (DO NOT USE AS SINGLE COMMAND) |
| back|   Exit from chosen exploit |
| exit |   Exit BlueMap |