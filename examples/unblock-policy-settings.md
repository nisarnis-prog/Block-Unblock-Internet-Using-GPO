# Unblock Internet Access

Create an unlinked GPO and use **User Configuration → Preferences → Windows Settings → Registry** with hive **HKEY_CURRENT_USER** and key `Software\Microsoft\Windows\CurrentVersion\Internet Settings`.

| Value name | Action | Example direct-access baseline |
| --- | --- | --- |
| ProxyEnable | Update | REG_DWORD 0 |
| ProxyServer | Delete | Named value only |
| ProxyOverride | Delete | Named value only |

If the baseline uses a managed proxy, restore the recorded values instead. Review AutoDetect, PAC, per-connection options and browser or legacy restrictions. Preferences can persist after a link is disabled.

In LAB1’s **Linked Group Policy Objects** tab, disable the Block link and confirm its inactive state. Retain the GPO object. Link Unblock at LAB1, refresh the pilot account’s policy, restart the browser, and retest normal browsing.
