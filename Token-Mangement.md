## Token management

During an engagement, the use of a JWT token is required to impersonate the account and execute the different exploits.
There are two methods to manage tokens - manual and automated. In both cases, when the token has been loaded, the target subscription and metadata (such as scopes, privileges, and permissions are set up automatically).

### Manual Method

**Load New Token:**

To load a new token, use the **_Token/SetToken_** exploit command:

```
$ bluemap >> use Token/SetToken
$ exploit(Token/SetToken) >> run
Please paste your Azure token here:
Enter Token: eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsIng1dCI6I.........
```

**Switch/Reset Token:**

To reset the current token, use the following command:

```
$ exploit(Token/GenToken) >> deltoken
Resetting token..
$ exploit(Token/GenToken) >>
```

Then, set a new one with the _Token/SetToken_ again.


