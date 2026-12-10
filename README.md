# proteomics

A Claude Code plugin marketplace for proteomics.

## Add it to Claude Code

```
claude plugin marketplace add pcarvalho75/proteomics
```

Then install the plugin:

```
claude plugin install proteomics@proteomics
```

## Adding a plugin

Put the plugin in `plugins/<plugin-name>/` and add an entry to `.claude-plugin/marketplace.json`:

```json
{ "name": "<plugin-name>", "source": "./plugins/<plugin-name>" }
```
