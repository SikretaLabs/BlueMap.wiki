In Azure, the assigned scope for directory objects can be at four levels (management group, subscription, resource group, and resource).
During engagement, you might discover that the user has limited or broad permissions within a specific subscription and resources. In BlueMap, you can switch the target dynamically in a way that will support your opsec operations.

In BlueMap, a target means a chosen subscription. 

###  Get Subscriptions

When JWT has been loaded, you can use **subs** and **sts** command to see available subscriptions and set one as current target:

```
$ bluemap >> subs
+---+--------------------------------------+----------------------+---------+-----------------------+---------------+
| # |            SubscriptionId            |     displayName      |  State  |          Plan         | spendingLimit |
+---+--------------------------------------+----------------------+---------+-----------------------+---------------+
| 0 | 21b360b9-96eb-448a-8298-7ccaae103f97 | Azure subscription 1 | Enabled | PayAsYouGo_2014-09-01 |      Off      |
+---+--------------------------------------+----------------------+---------+-----------------------+---------------+
$ bluemap >> sts 21b360b9-96eb-448a-8298-7ccaae103f97
Set to target SubscriptionId 21b360b9-96eb-448a-8298-7ccaae103f97
$ bluemap >>
```

### List subscription resources

To obtain subscription resources use the command **_get_res_** as following:

```
$ bluemap >> get_target
Current Target SubscriptionId = 21b360b9-96eb-448a-8298-7ccaae103f97
$ bluemap >> get_res
Listing resources under SubscriptionId = 21b360b9-96eb-448a-8298-7ccaae103f97...
+----+---------------------------------------------------+----------------------------------------------------+------------+
| #  |                   Resource Name                   |                        Type                        |  Location  |
+----+---------------------------------------------------+----------------------------------------------------+------------+
| 1  |      Failure Anomalies - azurepentestcloudweb     | microsoft.alertsmanagement/smartDetectorAlertRules |   global   |
| 2  |        Application Insights Smart Detection       |          microsoft.insights/actiongroups           |   global   |
.....
```

