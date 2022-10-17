## BlueMap Basics

### Non-Interactive vs. Interactive

BlueMap uses two diffrent interfaces:
1. Non-Interactive
2. Interactive Mode

The Non-Interactive mode is used for token manipulation and user context evaluation (i.e. whoami commands). However, the interactive way is mainly for running different exploits. In contrast, some exploits execute automatically, while others may ask for future details about the target (i.e. which resource the exploit should run?).

List of the available commands and their context:

|    TYPE   | Level |    EXPLOIT    | MODE  |    
|-----------|-------|---------------|-------|
| cve       |  1487 | Reader/ListAllUsers     |   646 | 
| panel     |   687 | Reader/ExposedAppServiceApps   |   622 | 
| edb       |   574 | Reader/ListAllAzureContainerRegistry      |   338 | 
| lfi       |   516 | Reader/ListAutomationAccounts        |   273 |
| xss       |   514 | Reader/DumpAllRunBooks       |   196 |
| wordpress |   443 | Reader/ListAllRunBooks   |   170 | 
| exposure  |   433 | Reader/ListAllVaults      |   167 |
| cve2021   |   361 | Reader/ListAppServiceSites |   151 | 
| rce       |   340 | Reader/ListVirtualMachines  |   139 | 
| wp-plugin |   338 | Reader/ListAllStorageAccounts    |   137 |
| wp-plugin |   338 | Reader/ListAllStorageAccounts    |   137 |
| wp-plugin |   338 | Reader/ListAllStorageAccounts    |   137 |
| wp-plugin |   338 | Reader/ListAllStorageAccounts    |   137 |
### Supported Exploits

# Scenario 1: Automatic Token Generation (via local Az module)
![](https://github.com/SikretaLabs/BlueMap/blob/master/docs/images/get_token.gif)

Scenario 3: Built-in human permissions and privileges scanner
![](https://github.com/SikretaLabs/BlueMap/blob/master/docs/images/privs_model.gif)

Scenario 2: Running exploit (aka "model" or "technique") with few clicks