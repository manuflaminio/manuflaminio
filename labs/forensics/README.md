# Digital forensics · Verify a working copy

**Guided exercise** · Ubuntu · Use a newly exported, non-sensitive lab log named `auth-lab.log` in a fresh directory.

The goal is to detect changes to a working copy while preserving the original export.

```bash
date -u
sha256sum auth-lab.log > original.sha256
cp --preserve=timestamps auth-lab.log working.log
sha256sum auth-lab.log working.log
```

Record both hashes. They should match before analysis. Now deliberately change only the disposable working copy.

```bash
printf '\nTRAINING MARKER\n' >> working.log
sha256sum working.log
sha256sum --check original.sha256
```

The working copy should have a different hash while the original still passes verification. A matching hash establishes consistency with the recorded baseline. It cannot establish who produced the export or whether it was complete.

## Evidence record

Record the export source, operator, UTC collection time, original hash, storage location and each transfer. Keep the baseline separately protected. Use a fresh verified copy for subsequent analysis.

[Portfolio](../../README.md)