# Verify the pilot

Run in Command Prompt in the affected standard user's session. `gpupdate /force` refreshes policy. The other commands report identity, resultant policy and the registry.

```bat
whoami /user
gpupdate /force
gpresult /scope user /r
gpresult /h "%TEMP%\gpo-pilot.html"
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings"
```

Confirm the expected GPO appears in the user's applied policy list, and that the registry matches the Block phase or restored baseline. Check the effective proxy settings and, for Edge, inspect `edge://policy`. Fully restart the browser and test the authorized portal, an ordinary test site, and a LAB2 control user. After restoration, verify ordinary browsing and any previously required proxy or PAC behavior. Keep the generated report private.
