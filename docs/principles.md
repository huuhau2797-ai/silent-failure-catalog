# Silent Failure Catalog

A silent failure reports success and produces a wrong or empty result. It differs from a loud failure, which reports its error immediately, and from a safe failure, which stops and leaves no wrong result behind. Silent failures are the dangerous kind because everything downstream trusts them.

The general defense, before the catalog: **never trust a success signal. Verify fresh evidence after the step** — the file exists, its size and hash match, the cell holds a value. Exit code 0 proves nothing about correctness.

## Catalog

| Failure | How it hides | The check that catches it |
|---|---|---|
| Download returns 0 bytes, no error | File exists, workflow continues | Check size after download; 0 bytes means re-fetch the right way before concluding anything |
| Upload overwrites a newer version | Upload succeeds; the newer edits vanish | Check the remote modification time immediately before uploading; download and verify after |
| Rename applied to the wrong field | Request accepted, name unchanged | Read the object back and compare the name |
| Cached spreadsheet values stale | Formulas look right, displayed values are old | Force recalculation, or read cached values and recompute independently |
| Total range misses inserted rows | Subtotal still computes, just over fewer rows | Derive the expected range from the structure, not from the formula |
| Search output truncated | Absence looks proven | Check whether output was cut before claiming "does not appear" |
| Count from memory | Number sounds precise | Count mechanically on the final file, in a separate command after the last edit |
| Hash copied from an old run | Verification appears to pass | Hash twice, seconds apart, after the final save; both must match |
| Images re-anchored after re-save | Document opens fine, pictures moved | Compare image anchors by identity after every re-save or rebuild, not just the total count |
| Tool silently changes data types | Values display the same | Check types explicitly; codes, dates and quantities are the usual victims |
| Success message for a queued action | Work looks done, nothing ran | Confirm the end state, not the acceptance receipt |

## Keeping the catalog

- Add each new silent failure form with its real case, in the round where it is found. A catalog entry without a case becomes folklore.
- Every entry names the check, and the check lives where the work happens — in the process or script, not only in this document.
- When a tool changes, re-test its catalog entries. Silent failures are version-specific; yesterday's check may guard a door that moved.
