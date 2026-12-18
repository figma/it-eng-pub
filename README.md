# it-eng-pub

`Nudge/` hosts the JSON reminder profiles. Fleet's DDM declarations enforce
macOS updates; changing these JSONs does not assign them to devices.

When updating the reminders, use the target version from the matching Fleet DDM
declarations and the planned Nudge reminder deadline:

- macOS 26 uses the production macOS 26 target.
- macOS 27 uses the production macOS 27 target.

Set `requiredInstallationDate` without a timezone so the deadline is the
same local time on each Mac. If the deadline matches Fleet DDM, copy
`TargetLocalDateTime` directly. The macOS 11–15 and pilot profiles retain their
separate settings.
