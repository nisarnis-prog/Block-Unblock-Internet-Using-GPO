# Block & Unblock Internet Access Using Group Policy

![Block & Unblock Internet Access Using GPO. Prepared by Nisar Muhammad.](assets/repository-banner.png)

**[Download the complete illustrated beginner PDF guide](Documentation/Block_Unblock_Internet_GPO_Guide.pdf?raw=1)** · **[Read the PDF on GitHub](Documentation/Block_Unblock_Internet_GPO_Guide.pdf)** · [Archived 14-page guide (v1.0.0)](https://github.com/nisarnis-prog/Block-Unblock-Internet-Using-GPO/releases/download/v1.0.0/Block_Unblock_Internet_GPO_Guide.pdf)

Configure and reverse a centrally managed, user-scoped Windows proxy restriction. This complete Windows Server 2022 beginner tutorial uses 51 numbered instructions across 32 pages, with illustrated clicks and fields, expected results, and a complete Block-to-Unblock walkthrough for a fictional lab pilot.

## What the guide covers

- Create and scope the **Block Internet Access** and **Unblock Internet Access** GPOs.
- Apply Registry Preferences to a pilot user OU and test a proxy bypass for an exam portal and its dependencies.
- Verify both Group Policy processing and browser behavior, then restore the recorded proxy baseline.

## Prerequisites and environment

Use an authorized Active Directory domain, domain-joined Windows clients, Group Policy Management Console, delegated permissions and a supported browser configured to use the Windows proxy settings. The guide uses the fictional domain `corp.example.com`. Its console illustrations and browser outcomes are simulations. The workflow was checked against vendor documentation and has no live lab validation attached.

## Example configuration

In **User Configuration → Preferences → Windows Settings → Registry**, configure individual items under `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings`.

| Value | Block example | Unblock example for a direct-access baseline |
| --- | --- | --- |
| `ProxyEnable` | Update DWORD `1` | Update DWORD `0` |
| `ProxyServer` | Update string `127.0.0.1:80` | Delete this value |
| `ProxyOverride` | Update string `exam.example.com;<local>` | Delete this value |
| `AutoDetect` | Update DWORD `0` and check effective auto-detection | Restore the captured baseline |

The example assumes the local proxy endpoint is unavailable. The bypass permits direct requests. `<local>` broadens bypass to simple host names on clients that honor it, so omit it unless required. Review PAC, per-connection auto-detection and browser-specific policy separately.

## Pilot, verify, and reverse

1. Record the current proxy baseline, back up affected GPOs and identify a pilot user under **Computer Labs → LAB1 → Users**.
2. Create Block, configure the [example settings](examples/block-policy-settings.md), and link the GPO to LAB1.
3. Refresh the pilot user’s policy. Use the [verification commands](examples/verification-commands.md) and test the portal, its dependencies, an ordinary site and a LAB2 control account.
4. Disable or remove only the Block link on LAB1. Link Unblock and apply the [restoration settings](examples/unblock-policy-settings.md).
5. Verify policy scope, the effective proxy baseline and browser behavior again.

## Security limitations and responsibilities

This approach affects applications that honor the configured proxy. A proxy bypass does not provide a secure allowlist or exam lockdown. Use an approved firewall policy when strict network-level enforcement is needed. Test browser and Windows versions, authorization, GPO scope, backups and rollback before broad deployment. Keep real policy reports and infrastructure details private.

This material is provided as is, without warranty. Original documentation and illustrations are licensed under [CC BY 4.0](LICENSE). Third-party marks and products remain the property of their owners.

## References

- [Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-management-console)
- [Group Policy processing and loopback](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-processing)
- [Group Policy Preferences](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-preferences)
- [Microsoft Edge proxy behavior](https://learn.microsoft.com/en-us/deployedge/configure-microsoft-edge-proxy-support)
- [FortiGate firewall policy](https://docs.fortinet.com/document/fortigate/7.4.9/administration-guide/826586/configuring-a-firewall-policy)

**Prepared by Nisar Muhammad**

[Instagram · @nisarmohammed](https://www.instagram.com/nisarmohammed/) · [GitHub · nisarnis-prog](https://github.com/nisarnis-prog)
