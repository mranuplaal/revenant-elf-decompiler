# Changelog

All notable changes to the REVENANT ELF Decompiler project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project structure with README and LICENSE
- Comprehensive documentation for all features
- Usage examples and browser requirements

## [1.0.0] - Initial Release

### Added
- Browser-native Linux ELF decompiler
- Multi-tab interface (Overview, Decompiler, Disassembly, Hex, Strings, Sections, Symbols)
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

### Security
- All binaries processed client-side, no data leaves the browser
- No network requests during analysis
- Secure handling of binary data via ArrayBuffer

## [0.1.0] - Beta

### Added
- Initial ELF parser
- Basic disassembly engine
- First prototype decompiler output