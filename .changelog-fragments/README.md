# Changelog fragments

Add a uniquely named Markdown file for each PR with changes to release. List
the affected components on the first line, separated by spaces. For example:

```markdown
Components: bundle-addon upload-pack

Describe the behavior change and any migration steps.
```

Component names match the tag prefixes. The release PR turns fragments into
bullets in the component changelogs. See [Versioning](../README.md#versioning)
for the release procedure.
