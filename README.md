# Astra Plugins Official

Official curated plugin collection for [Astra Studio](https://github.com/VanLengs/floppy).

## Structure

Each subdirectory is a plugin following the Claude Plugin Specification:

```
official-core/          # Core connectors and shared utilities
  .claude-plugin/
    plugin.json
  skills/
  hooks/
```

## Adding to Astra Studio

In Astra Studio → Customize → Plugin Sources → Add Source:

```
https://github.com/VanLengs/astra-plugins-official
```

Or via CLI:

```bash
python -m plugin.cli sources add https://github.com/VanLengs/astra-plugins-official --trust verified --label "Astra Official"
```
