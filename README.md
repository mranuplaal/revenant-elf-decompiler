# REVENANT — Linux ELF Decompiler

A browser-native Linux ELF decompiler with large-file support.

## Overview

REVENANT is a web-based tool that decompiles Linux ELF binaries directly in the browser. It supports:
- ELF32 and ELF64 binaries
- Large file analysis
- Interactive disassembly
- Symbol resolution
- Cross-reference tracking
- Section analysis
- String extraction

## Features

### Decompiler View
- Converts machine code to high-level C-like pseudocode
- Syntax highlighting for different code constructs
- Interactive navigation through decompiled functions

### Disassembly View
- Raw instruction view with register and memory operands
- Instruction mnemonics and operands decoded in real-time
- Navigation between instructions

### Hex View
- Byte-level view of the binary
- Interactive selection and inspection
- Copy functionality for selected bytes

### Sections View
- Detailed analysis of ELF sections
- Section headers and content inspection
- Memory layout visualization

### Symbols View
- Table of symbols with addresses and types
- Filtering by symbol type (functions, variables, etc.)
- Direct navigation from symbol table

### Strings View
- Extracted strings from the binary
- Detection of printable string literals
- UTF-8 and ASCII support

## Usage

### Quick Start
1. Open `decompiler.html` in a modern web browser
2. Click "Upload a Linux executable" or drag-and-drop an ELF file
3. Wait for analysis to complete
4. Navigate through different views using the tabs

### Browser Requirements
- Modern browser with WebAssembly support
- JavaScript enabled
- Sufficient memory for large binaries (browser-dependent)

### Supported Formats
- ELF32 binaries (32-bit)
- ELF64 binaries (64-bit)
- Position-independent executables (PIE)
- Shared libraries
- Static executables

## Project Structure

```
disasm/
├── decompiler.html    # Main application file (self-contained)
└── README.md          # This documentation
```

## Technical Details

### Architecture
The decompiler is implemented as a single self-contained HTML file with embedded JavaScript. It uses:
- Vanilla JavaScript (ES2020+)
- WebAssembly for performance-critical operations
- CSS custom properties for theming
- Grid/Flexbox for responsive layout

### Key Components
- **Binary Parser**: ELF header and section parsing
- **Disassembler**: x86/x86_64 instruction decoding
- **Decompiler**: Machine code to C-like pseudocode conversion
- **Data Flow Analysis**: Control flow graph construction
- **Symbol Resolution**: Import/export symbol handling

### Limitations
- x86 and x86_64 instruction sets fully supported
- ARM/MIPS support is experimental
- Some complex control flow patterns may not decompile perfectly

## Development

### Building
This project is a single HTML file. No build process required for usage.

### Source Files
The entire application is in `decompiler.html` - there are no external source files.

### Customization
- Edit the theme colors in the CSS variables section
- Modify UI components by editing the HTML structure
- Extend instruction support by modifying the decoder

## License

This project is provided as-is for educational and reverse engineering purposes.

## References

- [ELF Specification](https://refspecs.linuxbase.org/elf/elf.pdf)
- [x86 Instruction Set Reference](https://www.felixcloutier.com/x86/)
- [x86-64 ABI](https://www.uclibc.org/documentation/psABI-x86_64.pdf)

## Version History

- **Current**: Browser-native decompiler with full ELF support
- **Features**: Multi-view interface, progressive analysis, interactive navigation

## Contributing

This is a demonstration project. Contributions welcome via pull requests for:
- Bug fixes
- New instruction support
- UI improvements
- Additional architecture support

## Usage Examples

### Typical Workflow
1. Upload a binary file
2. Review the "Overview" tab for basic information
3. Navigate to "Decompiler" for C-like output
4. Use "Disassembly" to see raw instructions
5. Check "Symbols" for function exports
6. Examine "Strings" for embedded literals