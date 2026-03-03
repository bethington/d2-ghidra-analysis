# Diablo 2 Ghidra Analysis

Diablo 2 reverse engineering analysis files, scripts, and documentation for use with [ghidra-mcp](https://github.com/bethington/ghidra-mcp).

## Structure

```
d2-analysis/
├── dll_exports/          # DLL ordinal export mappings (Storm, Fog, D2Client, etc.)
├── examples/             # D2 header files and structure references
│   ├── diablo2/          # D2 known structures and references
│   └── punit/            # pUnit struct documentation and guides
├── ghidra_scripts/       # D2-specific Ghidra automation scripts
├── docs/                 # Analysis notes, investigations, session docs
├── output/               # Function documentation output (generated per-binary)
├── scripts/              # Batch processing scripts (ordinal unification, etc.)
└── FunctionsTodo.txt     # Function documentation progress tracking
```

## Setup

This repo is designed to live inside the `ghidra-mcp` workspace as a nested repo:

```powershell
cd /path/to/ghidra-mcp
git clone https://github.com/bethington/d2-ghidra-analysis.git d2-analysis
```

The `d2-analysis/` folder is gitignored by the parent `ghidra-mcp` repo, so the two repos are tracked independently.

## Related

- [ghidra-mcp](https://github.com/bethington/ghidra-mcp) — Universal MCP server for Ghidra reverse engineering
