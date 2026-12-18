# it-eng-pub

`Nudge/` hosts the JSON reminder profiles. Fleet's DDM declarations enforce
macOS updates; changing these JSONs does not assign them to devices.

When updating the reminders, copy the target version and deadline from the
matching Fleet DDM declarations:

- macOS 14, 15, and 26 use the production macOS 26 target.
- macOS 27 uses the production macOS 27 target.
- The pilot profile uses the Canary targets for those same OS versions.

Copy `TargetLocalDateTime` to `requiredInstallationDate` without adding a
timezone so the deadline is the same local time on each Mac. The macOS 11–13
profiles retain their separate legacy upgrade settings.
