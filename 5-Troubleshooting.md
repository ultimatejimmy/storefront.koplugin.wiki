# Troubleshooting

| Symptom | Likely Cause | Suggested Fix |
| --- | --- | --- |
| Rate limit exceeded | Anonymous GitHub quota exhausted | Configure a PAT and retry after a few minutes |
| Missing README | Repo lacks `README.md` or request failed | Confirm file exists upstream, then rerun **View README** while online |
| Patch not listed | Repository is not named `KOReader.patches` (or similar) and/or the `koreader-user-patch` topic is missing | Ask the maintainer to add the correct topic |
