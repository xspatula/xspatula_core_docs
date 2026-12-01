# Docs update: dump_path in scheme file for setting up db

The scheme file for defining a new database and pg_users has a new object "dump_path". See the scheme file in `xspatula_core`. The new object must be added to the documentation in `_framework/scheme_file.md`. The way it works is explained in https://xspatula.github.io/xspatula_lucas_docs/lucas_2009/#dump-once-restore-in-minutes. Please update the docs in this repo with regard to this function.

## Done 2026-12-01 (Claude, xspatula_core_docs)

- `_framework/scheme_file.md`: `dump_path` added to the setup scheme example (matches `setup/zzz/scheme_template_setup.json`); new section `### dump_path` (default `~/xspatula/db_dump/<db>.dump`, `pg_bin_path`, path rules incl. `~/` vs `~xspatula`, keep dumps outside project, per-project file names), links to `/setup_db/dump_restore/` and LUCAS docs `#dump-once-restore-in-minutes`; Input files table updated.
- `_setup_db/dump_restore.md`: links to the new `scheme_file/#dump_path` anchor and to the LUCAS "Dump once, restore in minutes" section.
- Verified against `xspatula_core/setup/src_setup/lib_setup/dump_restore_db.py` (`DEFAULT_DUMP_FOLDER`, `pg_bin_path`). Local build OK, anchors/links checked.
