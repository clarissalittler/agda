# Agda Architecture Overview

## What is Agda?

**Agda 2.9.0** is a dependently-typed functional programming language and interactive theorem prover. It combines:

- A programming language with dependent types, allowing types to depend on values
- An interactive proof assistant based on Per Martin-Löf's intuitionistic type theory
- IDE integration (primarily Emacs) for interactive development with holes and refinement
- Multiple compilation backends (Haskell via MAlonzo, JavaScript)

**Key Features:**
- Dependent types and inductive families
- Parameterized modules with module instantiation
- Mixfix operators with user-defined syntax
- Full Unicode support
- Pattern matching with coverage checking
- Termination checking for all recursive functions
- Sized types for advanced termination proofs

## Repository Statistics

- **Primary Language:** Haskell (414 source files)
- **Supported GHC Versions:** 9.2.8 through 9.12.2
- **Version:** 2.9.0
- **License:** MIT
- **Build Systems:** Cabal (primary), Stack, Nix
- **Test Suite:** 1000+ test cases across multiple categories

## High-Level Architecture

Agda follows a **pipeline architecture** with multiple compilation stages:

```
┌─────────────────┐
│  Source Code    │  User writes .agda files
│  (.agda files)  │
└────────┬────────┘
         ↓
┌─────────────────┐
│     Parser      │  Alex (lexer) + Happy (parser)
│                 │
└────────┬────────┘
         ↓
┌─────────────────┐
│  Concrete AST   │  Raw syntax with location info
│                 │  Handles fixity and operators
└────────┬────────┘
         ↓
┌─────────────────┐
│  Scope Checker  │  Resolves names, checks scoping
│  + Desugarer    │  Expands syntactic sugar
└────────┬────────┘
         ↓
┌─────────────────┐
│  Abstract AST   │  Desugared, scope-resolved
│                 │
└────────┬────────┘
         ↓
┌─────────────────┐
│  Type Checker   │  The core: dependent type checking
│     (TCM)       │  Meta-variable solving, constraints
└────────┬────────┘
         ↓
┌─────────────────┐
│  Internal Form  │  Type-checked, normalized terms
│                 │  Universe levels resolved
└────────┬────────┘
         ↓
┌─────────────────┐
│ Treeless Form   │  Simplified intermediate repr.
│                 │  Backend-agnostic
└────────┬────────┘
         ↓
    ┌────┴────┐
    ↓         ↓
┌────────┐ ┌────────┐
│MAlonzo │ │   JS   │  Code generation
│(Haskell│ │Compiler│
└────────┘ └────────┘
```

## Directory Structure

```
agda/
├── src/                          # Source code
│   ├── full/Agda/               # Main implementation (414 Haskell files)
│   │   ├── Syntax/              # All syntax representations
│   │   │   ├── Concrete/        # Raw parsed syntax
│   │   │   ├── Abstract/        # Desugared syntax
│   │   │   ├── Internal/        # Type-checked terms
│   │   │   └── Treeless/        # Backend IR
│   │   ├── TypeChecking/        # Type checker (~30 modules)
│   │   │   ├── Monad/           # TCM monad (16 sub-modules)
│   │   │   ├── Rules/           # Type checking rules
│   │   │   ├── MetaVars/        # Meta-variable solving
│   │   │   └── ...
│   │   ├── Compiler/            # Code generation backends
│   │   │   ├── MAlonzo/         # Haskell backend
│   │   │   ├── JS/              # JavaScript backend
│   │   │   └── Treeless/        # IR transformations
│   │   ├── Interaction/         # IDE/REPL support
│   │   │   ├── Highlighting/    # Syntax highlighting
│   │   │   └── ...
│   │   ├── Termination/         # Termination checking
│   │   ├── Utils/               # 75 utility modules
│   │   └── Main.hs              # CLI entry point
│   ├── data/                    # Embedded data files
│   │   ├── lib/prim/            # Builtin Agda library
│   │   ├── emacs-mode/          # Emacs mode
│   │   └── JS/                  # JS runtime
│   └── agda-mode/               # Emacs mode setup
├── test/                        # Comprehensive test suite
│   ├── Succeed/                 # Positive tests
│   ├── Fail/                    # Negative tests
│   └── ...
├── doc/                         # Documentation
│   ├── user-manual/             # Sphinx docs
│   └── release-notes/
├── examples/                    # Example programs
├── Agda.cabal                   # Cabal package file
├── Makefile                     # Build system
└── HACKING.md                   # Developer guide
```

## The 8 Major Components

### 1. Syntax (`src/full/Agda/Syntax/`)

Handles all syntax representations at different compilation stages:

- **Concrete Syntax** (`Syntax/Concrete/`): Raw user input with full location info
  - Preserves mixfix operators, handles precedence
  - Contains all information for error messages

- **Abstract Syntax** (`Syntax/Abstract/`): After desugaring and scope resolution
  - Names are resolved to unique identifiers
  - Syntactic sugar is expanded

- **Internal Syntax** (`Syntax/Internal/`): Type checker's internal representation
  - Fully type-checked terms
  - 408+ data structures for types, terms, universes
  - Optimized for type checking operations

- **Treeless Syntax** (`Syntax/Treeless.hs`): Simplified form for backends
  - Eliminates dependencies on type information
  - Case trees instead of pattern matching
  - Closer to target languages

**Key Files:**
- `Syntax/Concrete.hs`: Concrete AST definitions
- `Syntax/Abstract.hs`: Abstract AST definitions
- `Syntax/Internal.hs`: Internal term representation (core!)
- `Syntax/Parser.hs`: Parser orchestration

### 2. Type Checking (`src/full/Agda/TypeChecking/`)

The heart of Agda - implements dependent type checking:

**The TCM Monad** (`TypeChecking/Monad/`):
- Central state monad for type checking
- Manages context, signature, constraints, meta-variables
- 16+ sub-modules for different aspects

**Core Type Checking:**
- `Rules/`: Type checking rules for declarations, terms, patterns
- `Conversion.hs`: Type equality checking
- `Constraints.hs`: Constraint solving
- `Reduce.hs`: Term normalization/reduction
- `MetaVars/`: Meta-variable unification

**Advanced Features:**
- `Coverage.hs`: Pattern coverage checking
- `Rewriting.hs`: Rewrite rules
- `SizedTypes/`: Sized type checking
- `InstanceArguments.hs`: Type class-like resolution
- `Level.hs`: Universe level inference

**Key Files:**
- `TypeChecking/Monad/Base.hs`: TCM monad definition
- `TypeChecking/Rules/Term.hs`: Term type checking
- `TypeChecking/Conversion.hs`: Conversion checking

### 3. Compiler (`src/full/Agda/Compiler/`)

Multiple backend implementations:

**Backend Framework:**
- `Backend.hs`: Abstract backend interface
- Pluggable architecture for new backends

**MAlonzo Backend** (Haskell):
- Compiles Agda to GHC Haskell
- `Compiler/MAlonzo/Compiler.hs`: Main compiler
- Handles primitives, strictness, type mapping

**JavaScript Backend:**
- Compiles to JavaScript
- `Compiler/JS/Compiler.hs`: JS code generation

**Treeless Compiler:**
- Shared intermediate representation
- Multiple optimization passes
- Simplifications, erasure, pattern compilation

**Key Files:**
- `Compiler/Backend.hs`: Backend interface
- `Compiler/ToTreeless.hs`: Convert to IR
- `Compiler/MAlonzo/Compiler.hs`: Haskell backend

### 4. Interaction (`src/full/Agda/Interaction/`)

IDE support and interactive development:

**Command Processing:**
- `InteractionTop.hs`: Main interaction loop
- `Command.hs`: Command definitions
- `CommandLine.hs`: CLI interface

**IDE Protocols:**
- `EmacsTop.hs`: Emacs-specific protocol
- `JSONTop.hs`: Generic JSON API for IDEs
- `AgdaTop.hs`: GHCi-like REPL

**Syntax Highlighting:**
- Multiple backends: Emacs, HTML, LaTeX, Vim
- `Highlighting/Generate.hs`: Core highlighting

**IDE Features:**
- `MakeCase.hs`: Case splitting
- `SearchAbout.hs`: Symbol search
- `BasicOps.hs`: Goal operations

**Key Files:**
- `Interaction/InteractionTop.hs`: Interaction orchestration
- `Interaction/EmacsTop.hs`: Emacs mode backend
- `Interaction/Highlighting/Generate.hs`: Highlighting

### 5. Termination (`src/full/Agda/Termination/`)

Ensures all recursive functions terminate:

- Structural recursion analysis
- Call graphs and size change principle
- Integration with sized types
- Dot patterns for marking descent

**Key Files:**
- `Termination/TermCheck.hs`: Main termination checker

### 6. Utils (`src/full/Agda/Utils/`)

75 utility modules providing:

- Data structures: AssocList, BiMap, Trie, graphs
- Monad combinators and lenses
- File and string utilities
- Pretty printing
- Hash tables and efficient structures
- Test infrastructure

**Key Files:**
- `Utils/Monad.hs`: Monad utilities
- `Utils/Pretty.hs`: Pretty printing
- `Utils/Graph.hs`: Graph algorithms

### 7. Packaging (`src/full/Agda/Packaging/`)

Module and library management:
- Package configuration
- Library dependencies
- Module resolution

### 8. Entry Points (`src/full/Agda/Main.hs`)

CLI and program entry:
- Command-line parsing
- Mode selection (check, compile, interactive)
- Option processing

## Key Architectural Patterns

### 1. Multi-Stage Compilation

Agda uses **multiple intermediate representations** for different purposes:

- **Concrete**: Preserves all source information for errors
- **Abstract**: Convenient for scope-checked operations
- **Internal**: Optimized for type checking
- **Treeless**: Optimized for code generation

Each stage has its own AST type, and transformations between stages are explicit.

### 2. Monadic Type Checking

The **TCM (Type Checking Monad)** encapsulates:

```haskell
newtype TCMT m a = TCM { unTCM :: IORef State -> Env -> m a }
```

- **Reader**: Immutable environment (options, context)
- **State**: Mutable state (signature, constraints, meta-vars)
- **IO**: For file operations, error reporting
- **Exception**: For type errors

All type checking operations run in this monad.

### 3. Meta-Variable Constraint Solving

Agda handles **unknown types** through meta-variables:

1. Create meta-variable for unknown
2. Continue type checking, generating constraints
3. Solve constraints via unification
4. If unsolved, report error or leave for later

This allows flexible type inference and interactive development.

### 4. Module System

Agda supports:
- **Nested modules**
- **Parameterized modules** (module M (x : A) where ...)
- **Module instantiation** (import M' = M value)
- **Renaming and hiding** on import

The scope checker handles module resolution.

### 5. Pattern Matching Compilation

Pattern matching is compiled to **decision trees**:

1. Check coverage (exhaustive, non-overlapping)
2. Compile to case trees (CompiledClause)
3. Evaluate by traversing the tree

This ensures efficient execution and complete coverage.

### 6. Pluggable Backends

The compiler uses an **abstract backend interface**:

```haskell
data Backend = Backend
  { backendName :: String
  , backendVersion :: Maybe String
  , options :: CommandLineOptions -> IO CommandLineOptions
  , preCompile :: CommandLineOptions -> TCM ()
  , postCompile :: ... -> TCM ()
  , preModule :: ... -> TCM ()
  , postModule :: ... -> TCM ()
  , compileDef :: ... -> TCM ()
  }
```

New backends implement this interface.

### 7. Interactive Development

Agda supports **holes (goals)** for incremental development:

```agda
f : Nat -> Nat
f x = ?  -- hole to fill later
```

The interaction mode provides:
- Type information for holes
- Case splitting
- Automatic filling
- Refinement

## Build System

Agda supports **three build systems**:

### Cabal (Primary)

```bash
cabal configure
cabal build
cabal install
```

Produces:
- `agda` executable (compiler/REPL)
- `agda-mode` executable (Emacs mode installer)
- Agda library (for tools using Agda as library)

### Stack

```bash
stack build
stack install
```

Multiple stack configurations for different GHC versions.

### Nix

```bash
nix build
```

Declarative builds with pinned dependencies.

### Make

```bash
make install           # Full optimized build
make quick-install     # Fast build without optimizations
make test             # Run test suite
```

The Makefile provides convenient targets wrapping Cabal/Stack.

## Key Dependencies

**Core:**
- `base`, `containers`, `mtl`, `transformers`
- `text`, `bytestring`, `filepath`, `directory`

**Parsing:**
- `happy` (parser generator)
- `alex` (lexer generator)

**Data Structures:**
- `vector`, `unordered-containers`, `pqueue`
- `boxes` (pretty printing)

**Serialization:**
- `zstd` (compressed interface files)
- `aeson` (JSON)

**REPL:**
- `haskeline` (interactive input)

**40+ total dependencies** - see `Agda.cabal` for complete list.

## Development Workflow

### Quick Development Cycle

1. **Make changes** to source files
2. **Build** with `cabal build` or `make quick-install`
3. **Test** specific test with `make test AGDA_TESTS=Test.agda`
4. **Run** with `cabal run agda -- file.agda`

### Interactive Development

```bash
# Start Emacs with Agda mode
emacs test.agda

# In Emacs:
# C-c C-l  - Load file
# C-c C-d  - Deduce type
# C-c C-n  - Normalize expression
# C-c C-c  - Case split
# C-c C-r  - Refine hole
```

### Testing

```bash
# Run all tests
make test

# Run specific test
make test AGDA_TESTS=Test.agda

# Run test category
make test AGDA_TESTS=Succeed/
```

### Documentation

```bash
# Build user manual
cd doc/user-manual
make html
```

Documentation is in Sphinx (reStructuredText).

## Where to Start Reading

### To Understand Type Checking:
1. `Syntax/Internal.hs` - Core term representation
2. `TypeChecking/Monad/Base.hs` - TCM monad
3. `TypeChecking/Rules/Term.hs` - Term type checking
4. `TypeChecking/Conversion.hs` - Type equality

### To Understand Parsing:
1. `Syntax/Concrete.hs` - Concrete AST
2. `Syntax/Parser.hs` - Parser entry point
3. `Syntax/Concrete/Operators/Parser.hs` - Operator parsing

### To Understand Compilation:
1. `Compiler/Backend.hs` - Backend interface
2. `Compiler/ToTreeless.hs` - IR conversion
3. `Compiler/MAlonzo/Compiler.hs` - Haskell backend

### To Understand IDE Support:
1. `Interaction/InteractionTop.hs` - Main loop
2. `Interaction/EmacsTop.hs` - Emacs protocol
3. `Interaction/Highlighting/Generate.hs` - Highlighting

## Common Modification Scenarios

See the companion guide **MODIFICATION_GUIDE.md** for detailed instructions on:

- Adding new syntax
- Adding new type checking rules
- Adding new backends
- Adding new built-in types
- Modifying error messages
- Adding IDE features

## Resources

- **User Manual**: `doc/user-manual/` (also at agda.readthedocs.io)
- **Developer Guide**: `HACKING.md`
- **Main Repository**: https://github.com/agda/agda
- **Issue Tracker**: https://github.com/agda/agda/issues
- **Agda Wiki**: https://wiki.portal.chalmers.se/agda/

## Next Steps

1. Read **COMPILATION_PIPELINE_TUTORIAL.md** to understand how code flows through the system
2. Read **TYPE_CHECKING_GUIDE.md** to understand the type checker
3. Read **BACKEND_TUTORIAL.md** to understand code generation
4. Read **MODIFICATION_GUIDE.md** when you're ready to make changes

Happy hacking!
