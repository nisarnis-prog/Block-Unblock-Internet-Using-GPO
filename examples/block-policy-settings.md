# Block Internet Access

Create an unlinked GPO in **Group Policy Objects**, then edit **User Configuration → Preferences → Windows Settings → Registry**. Add one **Update** item per row. The hive is **HKEY_CURRENT_USER**, and the key path is `Software\Microsoft\Windows\CurrentVersion\Internet Settings`.

| Value name | Type | Example data |
| --- | --- | --- |
| ProxyEnable | REG_DWORD | 1 |
| ProxyServer | REG_SZ | 127.0.0.1:80 |
| ProxyOverride | REG_SZ | `exam.example.com;<local>` |
| AutoDetect | REG_DWORD | 0 |

Confirm the client has no compatible proxy listener at the example endpoint. Replace the reserved exam host with an approved pilot endpoint and test its dependencies. Use the narrowest bypass and omit `<local>` unless it is needed. Check effective PAC and discovery settings separately from the `AutoDetect` value.

Link the GPO on **Computer Labs → LAB1**, verify it is enabled, and confirm the pilot user is in the Users child OU and can receive the GPO.
