# Contributing to REVENANT ELF Decompiler

Thank you for your interest in contributing! This document provides guidelines and information for contributors.

## Code of Conduct

This project follows a friendly and inclusive environment. Be respectful and constructive in all interactions.

## How to Contribute

### Reporting Issues

Use the [GitHub issue tracker](https://github.com/issues) to report bugs or request features:

1. Check existing issues to avoid duplicates
2. Use a clear and descriptive title
3. Describe the problem or feature request in detail
4. Include steps to reproduce (for bugs)
5. Include relevant system information (browser, OS, binary format)

### Pull Requests

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes
4. Add tests if applicable
5. Update documentation as needed
6. Submit a pull request with a clear description

### Development Setup

Since this is a single-file HTML application:

1. Clone the repository
2. Open `decompiler.html` in a modern browser for testing
3. No build tools or npm dependencies required
4. Use browser developer tools for debugging

## Development Guidelines

### Code Style

- Use standard JavaScript/ES2020 syntax
- Keep functions focused and readable
- Add comments for complex algorithms
- Follow existing code patterns in the file

### Architecture

The project is structured as follows:

- **UI Layer**: CSS and HTML structure
- **Parsing**: ELF header/section parsing
- **Disassembly**: x86/x86_64 instruction decoding
- **Decompilation**: Control flow and data flow analysis
- **Rendering**: View updates and state management

### Key Areas to Improve

1. **Instruction Set Support**: Add more x86/x86_64 instructions
2. **Architecture Support**: ARM, MIPS, and other architectures
3. **Decompiler Quality**: Improve C-like output accuracy
4. **Performance**: Optimize for large binaries
5. **UI/UX**: Enhance user experience

## Types of Contributions

### Bug Fixes
- Identify and fix issues in parsing, disassembly, or decompilation
- Improve error handling
- Fix UI glitches

### New Features
- Add instruction support
- Add new architecture support
- Improve analysis algorithms

### Documentation
- Clarify existing documentation
- Add examples and tutorials
- Fix typos and grammar

### Testing
- Create test binaries for various scenarios
- Document edge cases
- Verify decompiler output quality

## Project Structure

```
disasm/
├── decompiler.html    # Main application file
├── README.md          # User documentation
├── CONTRIBUTING.md    # This file
├── LICENSE            # MIT License
├── CHANGELOG.md       # Version history
└── .github/
    └── ...            # Issue templates, etc.
```

## Questions?

Feel free to open an issue with the "question" label for any questions about contributing.