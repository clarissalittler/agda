# Agda Implementation Documentation

Welcome to the comprehensive documentation for the Agda implementation! This collection of guides will help you understand how Agda works internally and how to modify it.

## Documentation Overview

### 1. **[ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md)** - Start Here!

**Read this first** to get a high-level understanding of Agda's architecture.

**Topics covered:**
- What is Agda and what does it do?
- Directory structure and organization
- The 8 major components (Syntax, Type Checking, Compiler, Interaction, etc.)
- Key architectural patterns
- Build system overview
- Where to start reading code

**Best for:** Getting oriented in the codebase, understanding the big picture

---

### 2. **[COMPILATION_PIPELINE_TUTORIAL.md](COMPILATION_PIPELINE_TUTORIAL.md)** - How Code Flows

A detailed walkthrough of how Agda code flows from source to executable.

**Topics covered:**
- The compilation pipeline: Concrete → Abstract → Internal → Treeless → Target
- Each intermediate representation (AST) and its purpose
- Lexing and parsing
- Scope checking and desugaring
- Type checking process
- Treeless IR conversion
- Backend code generation
- Complete examples at each stage

**Best for:** Understanding how your code is processed, debugging compilation issues

---

### 3. **[TYPE_CHECKING_GUIDE.md](TYPE_CHECKING_GUIDE.md)** - The Type Checker

Deep dive into Agda's type checking system and the TCM monad.

**Topics covered:**
- Dependent type checking fundamentals
- The TCM (Type Checking Monad) in detail
- TCM State and Environment
- Type checking rules for terms, functions, and data types
- Meta-variables and constraint solving
- Conversion checking and reduction
- Pattern matching and coverage checking
- Termination checking
- Practical examples and debugging tips

**Best for:** Understanding type checking, working on type system features, debugging type errors

---

### 4. **[BACKEND_TUTORIAL.md](BACKEND_TUTORIAL.md)** - Code Generation

Complete guide to Agda's compiler backends and code generation.

**Topics covered:**
- Backend architecture
- Treeless intermediate representation
- MAlonzo (Haskell) backend in detail
- JavaScript backend in detail
- Backend interface and lifecycle
- Adding a new backend (step-by-step)
- Optimization passes
- Primitives and FFI

**Best for:** Working on code generation, adding backend features, creating new backends

---

### 5. **[MODIFICATION_GUIDE.md](MODIFICATION_GUIDE.md)** - Making Changes

Practical guide for modifying the Agda codebase with step-by-step examples.

**Topics covered:**
- Development setup and workflow
- Adding new syntax (with complete example)
- Adding type checking rules
- Adding built-in types and functions
- Adding primitives
- Modifying error messages
- Adding IDE features
- Adding backend features
- Adding command-line options
- Testing your changes
- Debugging tips and best practices

**Best for:** Actually implementing changes, adding features, fixing bugs

---

## Reading Path

### For New Contributors

1. **Start with:** [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md)
   - Get the big picture
   - Understand the component structure
   - Know where to find things

2. **Then read:** [COMPILATION_PIPELINE_TUTORIAL.md](COMPILATION_PIPELINE_TUTORIAL.md)
   - Understand how code flows
   - See examples at each stage
   - Learn the AST representations

3. **Deep dive:** Choose based on your interest:
   - **Type systems?** → [TYPE_CHECKING_GUIDE.md](TYPE_CHECKING_GUIDE.md)
   - **Code generation?** → [BACKEND_TUTORIAL.md](BACKEND_TUTORIAL.md)
   - **Ready to code?** → [MODIFICATION_GUIDE.md](MODIFICATION_GUIDE.md)

### For Specific Tasks

| Task | Read This |
|------|-----------|
| Adding new syntax | MODIFICATION_GUIDE.md § Adding New Syntax |
| Understanding type errors | TYPE_CHECKING_GUIDE.md § Debugging Type Checking |
| Working on compiler | BACKEND_TUTORIAL.md |
| Adding IDE features | MODIFICATION_GUIDE.md § Adding IDE Features |
| Understanding meta-variables | TYPE_CHECKING_GUIDE.md § Meta-Variables |
| Adding primitives | MODIFICATION_GUIDE.md § Adding Primitives |
| Creating new backend | BACKEND_TUTORIAL.md § Adding a New Backend |

### For Debugging

| Problem | Read This |
|---------|-----------|
| Parse error | COMPILATION_PIPELINE_TUTORIAL.md § Stage 1 |
| Scope error | COMPILATION_PIPELINE_TUTORIAL.md § Stage 3 |
| Type error | TYPE_CHECKING_GUIDE.md |
| Unsolved metas | TYPE_CHECKING_GUIDE.md § Meta-Variables |
| Coverage error | TYPE_CHECKING_GUIDE.md § Pattern Matching |
| Termination error | TYPE_CHECKING_GUIDE.md § Termination Checking |
| Backend error | BACKEND_TUTORIAL.md |

## Quick Reference

### Key Code Locations

```
src/full/Agda/
├── Syntax/                  # All AST representations
│   ├── Concrete/           # Parsed syntax
│   ├── Abstract/           # Desugared syntax
│   ├── Internal/           # Type-checked terms
│   └── Treeless/           # Backend IR
├── TypeChecking/           # Type checker
│   ├── Monad/              # TCM monad (16 modules)
│   ├── Rules/              # Type checking rules
│   └── MetaVars/           # Meta-variable solving
├── Compiler/               # Code generation
│   ├── MAlonzo/            # Haskell backend
│   └── JS/                 # JavaScript backend
├── Interaction/            # IDE support
└── Main.hs                 # Entry point
```

### Common Tasks Quick Links

- **Add syntax:** [MODIFICATION_GUIDE.md § Adding New Syntax](MODIFICATION_GUIDE.md#adding-new-syntax)
- **Add builtin:** [MODIFICATION_GUIDE.md § Adding Built-in Types](MODIFICATION_GUIDE.md#adding-built-in-types-and-functions)
- **Add primitive:** [MODIFICATION_GUIDE.md § Adding Primitives](MODIFICATION_GUIDE.md#adding-primitives)
- **Modify errors:** [MODIFICATION_GUIDE.md § Modifying Error Messages](MODIFICATION_GUIDE.md#modifying-error-messages)
- **Add backend:** [BACKEND_TUTORIAL.md § Adding a New Backend](BACKEND_TUTORIAL.md#adding-a-new-backend)
- **Debug type checking:** [TYPE_CHECKING_GUIDE.md § Debugging](TYPE_CHECKING_GUIDE.md#debugging-type-checking)

## External Resources

### Official Agda Resources

- **User Manual:** https://agda.readthedocs.io/ (for using Agda)
- **Main Repository:** https://github.com/agda/agda
- **Issue Tracker:** https://github.com/agda/agda/issues
- **Wiki:** https://wiki.portal.chalmers.se/agda/

### In This Repository

- **HACKING.md** - Developer contribution guide (in root)
- **CHANGELOG.md** - Record of changes (in root)
- **test/** - Test suite with many examples
- **doc/user-manual/** - User-facing documentation

## Contributing

When contributing to Agda:

1. **Read** [MODIFICATION_GUIDE.md](MODIFICATION_GUIDE.md)
2. **Make changes** following the guide
3. **Test** with `make test`
4. **Document** in CHANGELOG.md
5. **Submit PR** with clear description

## Getting Help

- **Understanding code?** Check these guides first
- **Found a bug?** Open an issue on GitHub
- **Need clarification?** Ask on the Agda mailing list or Discord
- **Contributing?** See HACKING.md in the root directory

## Document Organization

Each guide is:
- **Self-contained** - Can be read independently
- **Example-driven** - Includes code examples
- **Practical** - Focuses on understanding and doing
- **Cross-referenced** - Links to related sections

## Maintenance

These guides reflect Agda **version 2.9.0** as of the repository state.

If you find errors or have suggestions:
- Open an issue on GitHub
- Submit a PR with corrections
- Contact the maintainers

---

## Quick Start

**Brand new to the codebase?**

1. Read: [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md) (30 min)
2. Skim: [COMPILATION_PIPELINE_TUTORIAL.md](COMPILATION_PIPELINE_TUTORIAL.md) (see the examples)
3. Browse: Test files in `test/Succeed/` to see real Agda code
4. Try: Make a small change following [MODIFICATION_GUIDE.md](MODIFICATION_GUIDE.md)

**Want to understand how something works?**

1. Find it in [ARCHITECTURE_OVERVIEW.md](ARCHITECTURE_OVERVIEW.md) § "Where to Start Reading"
2. Read the relevant source files
3. Consult the detailed guides for context
4. Look at tests in `test/` for examples

**Ready to contribute?**

1. Pick an issue from GitHub or identify an improvement
2. Read relevant sections of [MODIFICATION_GUIDE.md](MODIFICATION_GUIDE.md)
3. Make your changes
4. Add tests
5. Submit PR

---

Happy hacking! 🎉
