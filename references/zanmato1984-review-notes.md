# Zanmato1984 Review Notes (Vectorized Focus)

Use these as pattern reminders when leaving review comments.

- PR 61767: Remind authors to update the vectorized implementation when scalar behavior changes (example location mentioned: `pkg/expression/builtin_string_vec.go`).
- PR 65150: Ask whether the vectorized version has the same bug and needs the same fix.
- PR 65007: Call out missing function variants in lists/tests (example: `uuid_timestamp` missing from a list).
- PR 65301: Suggest consolidating near-identical tests into a shared/table-driven helper to reduce duplication.
- PR 65007: Prefer keeping existing tests/coverage; propose follow-up CI or cleanup instead of removing tests in the same change.
