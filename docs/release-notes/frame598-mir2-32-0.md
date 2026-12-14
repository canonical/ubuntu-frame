# Frame 598 (Mir 2.32.0)

## 11 December 2026

These release notes cover new features and changes in Ubuntu Frame version `frame598-mir2-32-0`.

All Ubuntu Frame releases are designated as long-term support releases within a track.
This means they continue to receive security updates and critical bug fixes for five years.
With an Ubuntu Pro subscription, access to ESM (Expanded Security Maintenance) updates is available for ten years.

## Requirements and compatibility

For development and testing purposes, a machine or VM with a minimum of 1GB RAM is required.
In production, at least 2GB RAM is recommended.

## What’s new in Ubuntu Frame version<br />`frame598-mir2-32-0`

### Privileged Wayland clients

Ubuntu Frame can now grant additional Wayland protocols to selected snaps with the repeatable `--privileged-client` option:

```text
--privileged-client=snap:<snap-name>:<protocol-name>
```

Omitting the protocol name clears the protocol list previously configured for that snap.
This allows a snap to be granted only the privileged Wayland extensions it needs.

### Shutdown reliability

Ubuntu Frame now releases background client references safely during shutdown.
This fixes crashes on single-core systems, where a shutdown could leave Wayland objects being destroyed from a disconnected display.
