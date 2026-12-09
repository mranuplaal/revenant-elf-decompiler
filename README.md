# REVENANT — Linux ELF Decompiler

A browser-native Linux ELF decompiler with large-file support.

## Live Demo

Open in your browser: https://mranuplaal.github.io/revenant-elf-decompiler/

No installation required — runs entirely in your browser!

## Features

- Multi-tab interface: Overview, Decompiler, Disassembly, Hex, Strings, Sections, Symbols
- ELF32 and ELF64 binary support
- x86 and x86_64 instruction set decoding
- WebAssembly integration for performance
- Cross-reference tracking
- Symbol resolution and import table analysis
- String extraction and display
- Dark theme with color-coded elements
- File upload via drag-and-drop
- Bookmarking functionality
- Command palette (Cmd+K / Ctrl+K)
- Audio toggle for interface sounds
- Responsive grid layout
- Progress indicator during analysis

## Security

All binaries are processed client-side with no data leaving your browser.

## Development

### Building/Running

No build step required. Just open `decompiler.html` in a modern browser.

### Project Structure

```
├── decompiler.html    # Main application (single-file, self-contained)
├── CHANGELOG.md       # Version history
├── CONTRIBUTING.md    # Contribution guidelines
└── LICENSE            # MIT License
```

## API Reference (Core Functions)

The core logic includes:

- `readHeader(buffer)` — Parse ELF header, return sections and segments
- `parseProgramHeaders(buffer)` — Extract program segments
- `parseSectionHeaders(buffer)` — Extract section metadata
- `decodeInstruction(bytes)` — Decode x86/x86_64 instructions
- `decompileSection(data)` — Generate pseudocode for sections

## Version History

See [CHANGELOG.md](CHANGELOG.md) for version history.

## License

MIT — feel free to use, modify, and distribute

## Acknowledgments

- Inspired by IDA Pro, Ghidra, and other disassemblers
- Built with Web Assembly for native performance
