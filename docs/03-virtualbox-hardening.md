# VirtualBox hardening

## Objective
Reduce unnecessary host–guest interactions and the virtual machine attack surface.

## Security controls
| Feature | Status | Rationale |
|---|---|---|
| Shared clipboard | Disabled (operator confirmed) | Limit host–guest data exchange |
| Drag and drop | Disabled (operator confirmed) | Limit file transfers |
| Shared folders | None (settings inspected) | Avoid guest access to host files |
| USB controller | Disabled (screenshot verified) | Avoid unnecessary physical device access |
| Remote display | Disabled (screenshot verified) | Avoid unnecessary remote access |

## Procedure
Inspect General > Features, Shared Folders, USB, and Display > Remote Display. Disable unnecessary integrations. Save settings and recheck before booting.

## Security considerations
Apply least privilege and defense in depth. These settings reduce exposure but do not guarantee isolation. Keep VirtualBox and the host updated. Do not publish credentials, raw firewall configuration backups, or identifying screenshots.

## Validation
All five settings have been reviewed. On 2026-12-16, screenshots of the pfSense-Lab VM showed that both **Enable USB Controller** and **Enable Server** under Remote Display were unchecked.

Before the first boot, save the settings with **OK**, reopen the VM settings and confirm both options are still unchecked. Persistence and runtime isolation remain unverified.

## Lessons learned
Network isolation alone is insufficient: host–guest integration features also deserve review.

## References
- [Oracle VirtualBox security guide](https://www.virtualbox.org/manual/ch13.html)
