# Commander Rename System – v0.2.03

The commander identity can now be changed independently of the homeworld name. The overview includes a dedicated commander rename action.

- First commander rename: free.
- Subsequent commander renames: 10 Aetherium each.
- The commander rename counter is independent from `planetRenameCount`.
- Names accept 2–20 Unicode-letter / number / space / dot / apostrophe / hyphen characters and are safely escaped in HTML.
- Re-entering the current name does not charge or increment the counter.
- Insufficient Aetherium blocks a paid rename without mutating state.
- Existing saves keep their current `commander` and migrate `commanderRenameCount` to 0 if absent.
- The chosen name is persisted, displayed in the command bar and overview, and recorded in the report log.

The planet rename system remains independent: its first rename is still free and later renames still cost 10 Aetherium.
