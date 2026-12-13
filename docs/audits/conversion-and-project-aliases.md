# Conversion and project path aliases

Spec's format converter preserves ordinary document fields, including a top-level `error` field. Parse failures continue to report an error and leave the destination alone.

Read and safe-write checks accept absolute paths written under the shell's logical working directory when that directory resolves to the actual project. Resolved paths must still be contained by the project. The validation fixtures cover conversion round trips, a symlinked project path, and rejection of outside-project paths.

The pinned Kujo 1.1.0 runtime was used for CLI verification. The changed commands preserve help, exit codes, and output schemas.
