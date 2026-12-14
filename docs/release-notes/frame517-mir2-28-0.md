# Frame 517 (Mir 2.28.0)

These release notes cover new features and changes in Ubuntu Frame version `frame517-mir2.28.0`.

All Ubuntu Frame releases are designated as long-term support releases within a track. They receive security updates and critical bug fixes for five years. With an Ubuntu Pro subscription, access to Expanded Security Maintenance (ESM) updates is available for ten years.

## Requirements and compatibility

For development and testing, a machine or VM with at least 1GB of RAM is required. At least 2GB of RAM is recommended for production.

## What’s new in Ubuntu Frame version<br />`frame517-mir2.28.0`

### Recovery from configuration errors

When a configuration error prevents normal startup, Ubuntu Frame now restarts in safe mode with known-good defaults and displays a diagnostic screen to help recover the device. See [the diagnostic feature reference](../reference/the-diagnostic-feature.md).

### Shutdown reliability

Fixed a shutdown crash that could occur on single-core systems ([#355](https://github.com/canonical/ubuntu-frame/pull/355)).
