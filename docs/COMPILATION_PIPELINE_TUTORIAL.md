# Agda Compilation Pipeline: A Deep Dive

This tutorial explains how Agda code flows from source text to compiled output, walking through each stage of the compilation pipeline with examples.

## Table of Contents

1. [Pipeline Overview](#pipeline-overview)
2. [Stage 1: Lexing and Parsing](#stage-1-lexing-and-parsing)
3. [Stage 2: Concrete Syntax](#stage-2-concrete-syntax)
4. [Stage 3: Scope Checking and Desugaring](#stage-3-scope-checking-and-desugaring)
5. [Stage 4: Abstract Syntax](#stage-4-abstract-syntax)
6. [Stage 5: Type Checking](#stage-5-type-checking)
7. [Stage 6: Internal Syntax](#stage-6-internal-syntax)
8. [Stage 7: Treeless Conversion](#stage-7-treeless-conversion)
9. [Stage 8: Backend Code Generation](#stage-8-backend-code-generation)
10. [Putting It All Together](#putting-it-all-together)

## Pipeline Overview

Agda uses a **multi-stage compilation pipeline** where each stage transforms the representation:

```
┌─────────────────────────────────────────────────────────────┐
│                     Source Code (.agda)                      │
│                                                              │
│    data Nat : Set where                                     │
│      zero : Nat                                             │
│      suc  : Nat → Nat                                       │
│                                                              │
│    _+_ : Nat → Nat → Nat                                    │
│    zero  + n = n                                            │
│    suc m + n = suc (m + n)                                  │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓ [Lexer (Alex) + Parser (Happy)]
┌──────────────────────────────────────────────────────────────┐
│                    Concrete Syntax                           │
│  Location: src/full/Agda/Syntax/Concrete.hs                 │
│                                                              │
│  Preserves ALL source information:                          │
│  - Original token positions (for error messages)            │
│  - Comments and whitespace structure                        │
│  - Mixfix operators in their original form                  │
│  - Unresolved names                                         │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓ [Scope Checker + Desugarer]
┌──────────────────────────────────────────────────────────────┐
│                    Abstract Syntax                           │
│  Location: src/full/Agda/Syntax/Abstract.hs                 │
│                                                              │
│  After desugaring and scope resolution:                     │
│  - Names resolved to unique identifiers                     │
│  - Syntactic sugar expanded                                 │
│  - Module structure resolved                                │
│  - Operators desugared                                      │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓ [Type Checker (TCM)]
┌──────────────────────────────────────────────────────────────┐
│                    Internal Syntax                           │
│  Location: src/full/Agda/Syntax/Internal.hs                 │
│                                                              │
│  Fully type-checked representation:                         │
│  - All types inferred and checked                           │
│  - Meta-variables solved                                    │
│  - Universe levels resolved                                 │
│  - Pattern matching compiled to case trees                  │
│  - Optimized for normalization                              │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓ [ToTreeless conversion]
┌──────────────────────────────────────────────────────────────┐
│                    Treeless Syntax                           │
│  Location: src/full/Agda/Syntax/Treeless.hs                 │
│                                                              │
│  Simplified intermediate representation:                    │
│  - No dependent types (erased)                              │
│  - Case trees instead of pattern matching                   │
│  - Backend-agnostic optimizations applied                   │
│  - Closer to target languages                               │
└──────────────────────┬──────────────────────────────────────┘
                       │
           ┌───────────┴───────────┐
           ↓                       ↓
    ┌──────────────┐        ┌─────────────┐
    │   MAlonzo    │        │     JS      │
    │  (Haskell)   │        │  Compiler   │
    └──────┬───────┘        └──────┬──────┘
           ↓                       ↓
      .hs files                .js files
```

**Key Insight**: Each stage serves a specific purpose and has its own data type. Transformations between stages are explicit functions.

## Stage 1: Lexing and Parsing

### Input
Raw source text as a string.

### Process
1. **Lexer (Alex)** breaks text into tokens
2. **Parser (Happy)** builds concrete syntax tree
3. **Operator Parser** handles mixfix operators

### Code Locations
- Lexer specification: `src/full/Agda/Syntax/Parser/Lexer.x`
- Parser specification: `src/full/Agda/Syntax/Parser/Parser.y`
- Parser driver: `src/full/Agda/Syntax/Parser.hs`
- Operator parsing: `src/full/Agda/Syntax/Concrete/Operators/Parser.hs`

### Example

**Input text:**
```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)
```

**Lexer output (tokens):**
```
[UNDERSCORE, ID "plus", UNDERSCORE, COLON, ID "Nat", ARROW, ID "Nat", ARROW, ID "Nat",
 ID "zero", UNDERSCORE, ID "plus", UNDERSCORE, ID "n", EQUALS, ID "n",
 ID "suc", ID "m", UNDERSCORE, ID "plus", UNDERSCORE, ID "n", EQUALS, ID "suc", LPAREN, ...]
```

**Parser output:** Concrete syntax tree (see next section)

### How Mixfix Operators Work

Agda allows **mixfix operators** - identifiers with underscores marking argument positions:

```agda
if_then_else_ : {A : Set} → Bool → A → A → A

-- Usage
result = if true then 1 else 0
```

The operator parser:
1. Collects all operators in scope with their fixity
2. Builds a precedence grammar
3. Parses expressions according to precedence and associativity

**Code:** `Syntax/Concrete/Operators/Parser.hs`

## Stage 2: Concrete Syntax

### Purpose
Preserve ALL information from the source for error reporting.

### Data Types

**Key type:** `Expr` in `Syntax/Concrete.hs`

```haskell
data Expr
  = Ident QName                    -- Qualified name
  | Lit Range Literal              -- Literal value
  | QuestionMark Range (Maybe Int) -- Hole/meta
  | Underscore Range (Maybe String) -- Wildcard
  | App Range Expr NamedArg Expr   -- Application
  | Lam Range [LamBinding] Expr    -- Lambda
  | Pi Telescope Expr              -- Function type
  | Fun Range Expr Expr            -- Non-dependent function
  | Let Range [Declaration] Expr   -- Let binding
  | Paren Range Expr               -- Parenthesized
  | ... -- many more constructors
```

**Every constructor contains `Range`** - source location for error messages.

### Example

For our addition example:

```agda
_+_ : Nat → Nat → Nat
```

The concrete syntax might be (simplified):

```haskell
TypeSig
  (Ident (QName "_+_"))
  (Pi
    (Telescope [("_", Ident "Nat")])
    (Pi
      (Telescope [("_", Ident "Nat")])
      (Ident "Nat")))
```

### Key Features

1. **Location tracking**: Every node has source position
2. **Unresolved names**: "Nat" is just a string, not yet linked to definition
3. **Original syntax**: Preserves exactly how user wrote it
4. **Operator names**: "_+_" stored with underscores

### Code Exploration

Read these files to understand concrete syntax:

```bash
src/full/Agda/Syntax/Concrete.hs        # Main data types
src/full/Agda/Syntax/Concrete/Name.hs   # Names in concrete syntax
src/full/Agda/Syntax/Position.hs       # Position/Range types
src/full/Agda/Syntax/Literal.hs        # Literals
```

## Stage 3: Scope Checking and Desugaring

### Purpose
- Resolve names to their definitions
- Check that all names are in scope
- Expand syntactic sugar
- Build module structure

### Process

**Entry point:** `src/full/Agda/Syntax/Scope.hs`

The scope checker:
1. Builds symbol table for each scope
2. Resolves each name to unique identifier
3. Reports undefined names
4. Handles imports and module system
5. Desugars syntax (e.g., do-notation, record updates)

### Example

**Before scope checking:**
```agda
module Test where
  open import Data.Nat

  f : Nat → Nat
  f n = suc n
```

Names "Data.Nat", "Nat", "suc" are just strings.

**After scope checking:**
- "Data.Nat" → module reference to standard library module
- "Nat" → reference to data type Data.Nat.Nat
- "suc" → reference to constructor Data.Nat.suc
- "n" → local variable (bound in parameter)
- "f" → new definition in current module

### Name Resolution

Names in abstract syntax are **QName** (qualified names):

```haskell
data QName = QName
  { qnameModule :: ModuleName
  , qnameName   :: Name
  }
```

Each name knows:
- Which module it's defined in
- Its unique identifier
- Its original source location

### Desugaring

Several syntactic features are expanded:

1. **Record updates:**
   ```agda
   -- Before
   r { field1 = x }

   -- After (roughly)
   record { field1 = x; field2 = r .field2; ... }
   ```

2. **Pattern synonyms** expanded to their definitions

3. **Instance arguments** marked for resolution

4. **Copatterns** converted to projections

### Code Exploration

```bash
src/full/Agda/Syntax/Scope.hs                    # Scope checking
src/full/Agda/Syntax/Translation/ConcreteToAbstract.hs  # Main translation
src/full/Agda/Syntax/Abstract/Name.hs           # Abstract names
```

## Stage 4: Abstract Syntax

### Purpose
Convenient representation after scope checking, before type checking.

### Data Types

**Key type:** `Expr` in `Syntax/Abstract.hs`

```haskell
data Expr
  = Var Name                      -- Variable reference
  | Def QName                     -- Definition reference
  | Con QName                     -- Constructor reference
  | Lit Literal                   -- Literal
  | Meta MetaInfo                 -- Meta variable
  | App AppInfo Expr (NamedArg Expr)  -- Application
  | Lam LamBinding Expr          -- Lambda
  | Pi (Telescope Expr) Expr     -- Dependent function type
  | Fun Expr Expr                -- Non-dependent function
  | Let LetInfo [LetBinding] Expr -- Let
  | ... -- more constructors
```

**Differences from concrete:**
- Names are resolved (QName instead of strings)
- Less location info (still some for errors)
- Simpler structure (some syntax desugared)
- Module structure resolved

### Example

Our addition in abstract syntax (simplified):

```haskell
-- Type signature
FunDef
  (QName "Test._+_")  -- Fully qualified
  (Pi
    (Telescope [Dom "Nat"])  -- "Nat" is QName to Data.Nat.Nat
    (Pi
      (Telescope [Dom "Nat"])
      (Def (QName "Data.Nat.Nat"))))

-- Clauses
[ Clause
    [Con (QName "Data.Nat.zero"), VarP "n"]
    (Var "n")
, Clause
    [ConP (QName "Data.Nat.suc") [VarP "m"], VarP "n"]
    (App (Con "Data.Nat.suc")
         (App (Def "Test._+_") [Var "m", Var "n"]))
]
```

### Key Features

1. **Resolved references**: All names point to definitions
2. **Module qualified**: QNames include module paths
3. **Type checked?**: NO - types not yet verified
4. **Patterns**: Pattern matching still explicit

### Code Exploration

```bash
src/full/Agda/Syntax/Abstract.hs           # Main AST
src/full/Agda/Syntax/Abstract/Name.hs     # Qualified names
src/full/Agda/Syntax/Abstract/Pattern.hs  # Patterns
src/full/Agda/Syntax/Abstract/Views.hs    # Smart views on AST
```

## Stage 5: Type Checking

### Purpose
- Verify all types are correct
- Infer missing types
- Solve meta-variables
- Check termination
- Compile patterns

### The TCM Monad

ALL type checking happens in the **TCM (Type Checking Monad)**:

```haskell
newtype TCMT m a = TCM
  { unTCM :: IORef TCState -> TCEnv -> m a }

type TCM = TCMT IO
```

The monad provides:
- **State** (TCState): Signature, constraints, meta-variables
- **Environment** (TCEnv): Current context, options
- **IO**: File operations, error reporting
- **Exceptions**: Type errors

**Location:** `src/full/Agda/TypeChecking/Monad/Base.hs`

### Type Checking Process

1. **Check declarations** (`TypeChecking/Rules/Decl.hs`)
   - Data types
   - Function signatures
   - Function clauses

2. **Check terms** (`TypeChecking/Rules/Term.hs`)
   - Expression has expected type
   - Create meta-variables for unknowns
   - Generate constraints

3. **Solve constraints** (`TypeChecking/Constraints.hs`)
   - Unify meta-variables
   - Solve type equations
   - Iterate until fixed point

4. **Check patterns** (`TypeChecking/Coverage.hs`)
   - Exhaustive coverage
   - No overlapping patterns
   - Compile to case trees

5. **Check termination** (`Termination/`)
   - Structural recursion
   - Sized types
   - Call graphs

### Example: Type Checking Addition

**Input (abstract syntax):**
```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)
```

**Type checking steps:**

1. **Check signature:**
   ```
   Check: "_+_" has type "Nat → Nat → Nat"

   - "Nat" must be a type → Look up in signature → OK
   - Result is well-formed type → OK
   ```

2. **Check first clause:**
   ```
   Clause: zero + n = n

   - Pattern: zero + n
     - zero : Nat → OK
     - n : Nat (bind variable in context)
   - Body: n
     - n : Nat (from context)
     - Expected: Nat
     - Nat == Nat → OK
   ```

3. **Check second clause:**
   ```
   Clause: suc m + n = suc (m + n)

   - Pattern: suc m + n
     - suc : Nat → Nat → OK
     - m : Nat (bind in context)
     - n : Nat (bind in context)
   - Body: suc (m + n)
     - m + n : Check application
       - m : Nat, n : Nat
       - _+_ : Nat → Nat → Nat
       - Result : Nat
     - suc (m + n) : Nat → Nat applied to Nat → Nat
     - Expected: Nat → OK
   ```

4. **Check coverage:**
   ```
   Patterns: [zero, n], [suc m, n]

   - Cover all constructors of first argument?
     Nat has: zero, suc → YES ✓
   - No overlaps? Check ✓
   ```

5. **Check termination:**
   ```
   Recursive calls: m + n

   - Call with: m (where pattern is suc m)
   - m is structurally smaller than suc m → OK ✓
   ```

**Output:** Function added to signature with compiled clauses.

### Meta-Variables

When type checking, Agda creates **meta-variables** for unknowns:

```agda
id : {A : Set} → A → A
id x = x

-- Checking: id 5
-- Creates: ?0 : Set (meta for implicit A)
-- Constraint: ?0 = Nat (from checking 5 : ?0)
-- Solves: ?0 := Nat
```

Meta-variables are solved by:
- Unification
- Constraint propagation
- Pattern unification

**Code:** `TypeChecking/MetaVars/`

### Code Exploration

```bash
src/full/Agda/TypeChecking/Monad/Base.hs      # TCM monad
src/full/Agda/TypeChecking/Rules/Term.hs     # Term checking
src/full/Agda/TypeChecking/Rules/Decl.hs     # Declaration checking
src/full/Agda/TypeChecking/Conversion.hs     # Type equality
src/full/Agda/TypeChecking/Reduce.hs         # Normalization
src/full/Agda/TypeChecking/MetaVars/         # Meta-variable solving
```

## Stage 6: Internal Syntax

### Purpose
Optimized representation for type-checked terms.

### Data Types

**Key type:** `Term` in `Syntax/Internal.hs`

```haskell
data Term
  = Var {-# UNPACK #-} !Int Elims    -- de Bruijn variable
  | Lam ArgInfo (Abs Term)            -- Lambda abstraction
  | Lit Literal                       -- Literal
  | Def QName Elims                   -- Defined function/constant
  | Con ConHead ConInfo Elims         -- Constructor
  | Pi (Dom Type) (Abs Type)          -- Function type
  | Sort Sort                         -- Universe
  | Level Level                       -- Level expression
  | MetaV MetaId Elims                -- Meta variable
  | DontCare Term                     -- Irrelevant term
  | Dummy String Elims                -- Impossible case
```

**Key features:**

1. **De Bruijn indices**: Variables are numbers, not names
   ```
   λ x → λ y → x    becomes    Lam (Lam (Var 1))
   ```
   Var 0 is innermost binding, Var 1 is next outer, etc.

2. **Eliminations**: Applications, projections stored separately
   ```haskell
   data Elim
     = Apply (Arg Term)      -- Function application
     | Proj QName            -- Record projection
     | IApply Term Term Term -- Path application (cubical)
   ```

3. **Types everywhere**: Every term knows its type

4. **Universe levels**: Explicit level expressions

### Example

Our addition in internal syntax:

```haskell
-- Type (simplified)
Pi (Dom Nat) (Abs (Pi (Dom Nat) (Abs Nat)))

-- Definition
FunDef
  { funClauses =
      [ Clause
          { clauseTel = [(Nat, "x"), (Nat, "y")]
          , clausePats = [ConP zero [], VarP "y"]
          , clauseBody = Var 0 []  -- y (de Bruijn 0)
          }
      , Clause
          { clauseTel = [(Nat, "x"), (Nat, "y")]
          , clausePats = [ConP suc [VarP "m"], VarP "y"]
          , clauseBody =
              Con suc [
                Def _+_ [Apply (Var 1), Apply (Var 0)]  -- m + y
              ]
          }
      ]
  , funCompiled = ... -- Case tree (see below)
  }
```

### Compiled Clauses

Pattern matching is compiled to **case trees** for efficient evaluation:

```haskell
data CompiledClauses
  = Case (Arg Int) (Case CompiledClauses)
  | Done [Arg String] Term
  | Fail

data Case a = Branches
  { conBranches :: [(QName, WithArity a)]  -- Constructor cases
  , litBranches :: [(Literal, a)]          -- Literal cases
  , catchAllBranch :: Maybe a              -- Catch-all
  , fallThrough :: Bool                    -- Continue on mismatch?
  }
```

For our addition:

```haskell
Case 0 $  -- Match on first argument (Var 0)
  Branches
    { conBranches =
        [ (zero, Done ["y"] (Var 0))  -- zero + y = y
        , (suc, Done ["m", "y"] (Con suc [Def _+_ [Var 1, Var 0]]))
        ]
    , litBranches = []
    , catchAllBranch = Nothing
    }
```

This tree is used for:
- Normalization (evaluating terms)
- Coverage checking (are all cases handled?)
- Code generation (convert to target language)

### Code Exploration

```bash
src/full/Agda/Syntax/Internal.hs              # Core term type (408 data structures!)
src/full/Agda/Syntax/Internal/Elim.hs        # Eliminations
src/full/Agda/TypeChecking/CompiledClause.hs # Case trees
src/full/Agda/TypeChecking/Reduce.hs         # Evaluation using case trees
```

## Stage 7: Treeless Conversion

### Purpose
Simplify internal syntax for code generation by:
- Erasing type information
- Simplifying case trees
- Removing dependencies
- Optimizing for target language

### Data Types

**Key type:** `TTerm` in `Syntax/Treeless.hs`

```haskell
data TTerm
  = TVar Int                           -- Variable (de Bruijn)
  | TDef QName                         -- Function reference
  | TCon QName                         -- Constructor
  | TLit Literal                       -- Literal
  | TApp TTerm [TTerm]                 -- Application
  | TLam TTerm                         -- Lambda (one arg)
  | TLet TTerm TTerm                   -- Let binding
  | TCase Int CaseInfo [TAlt] TTerm    -- Case expression
  | TPrim TPrim                        -- Primitive operation
  | TUnit                              -- Unit value
  | TSort                              -- Type (erased)
  | TErased                            -- Erased argument
  | TError TError                      -- Runtime error
  | TCoerce TTerm                      -- Unsafe coercion
```

**Much simpler than Internal!**

- No types on terms
- No eliminations (just application)
- Simple case expressions
- Primitive operations explicit

### Example

Our addition in treeless form:

```haskell
-- Type signature GONE (not needed for runtime)

-- Function body
TDef "_+"
  [ TCase 0 $  -- Match on arg 0
      [ TAlt (TACon "zero" 0) (TVar 1)  -- zero + y = y
      , TAlt (TACon "suc" 1) $           -- suc m + y = suc (m + y)
          TApp (TCon "suc")
               [TApp (TDef "_+") [TVar 0, TVar 1]]
      ]
  ]
```

### Conversion Process

**Entry:** `Compiler/ToTreeless.hs`

Steps:
1. **Erase types** - remove all type information
2. **Erase irrelevant arguments** - remove proof terms
3. **Lambda lift** - convert local functions to top-level
4. **Simplify case trees** - merge patterns, remove redundancy
5. **Inline primitives** - replace with target language operations

### Optimizations

**Location:** `Compiler/Treeless/*.hs`

Many optimization passes:

1. **Simplify** (`Simplify.hs`)
   - Constant folding
   - Dead code elimination
   - Inlining small functions

2. **Erase** (`Erase.hs`)
   - Remove unused bindings
   - Erase irrelevant data

3. **Case optimization** (`EliminateLiteralPatterns.hs`)
   - Merge case branches
   - Optimize integer matching

4. **Identity removal** (`Identity.hs`)
   - Remove identity coercions
   - Simplify type casts

### Example: Erasure

Consider:

```agda
Vec : Set → Nat → Set  -- Vector indexed by length

-- Length is runtime irrelevant!
head : {A : Set} {n : Nat} → Vec A (suc n) → A
```

In treeless:
- `{A : Set}` might be erased (if not needed for code)
- `{n : Nat}` **definitely** erased (only used in types)
- Only runtime-relevant arguments remain

### Code Exploration

```bash
src/full/Agda/Syntax/Treeless.hs              # Treeless AST
src/full/Agda/Compiler/ToTreeless.hs          # Conversion
src/full/Agda/Compiler/Treeless/Simplify.hs  # Optimizations
src/full/Agda/Compiler/Treeless/Erase.hs     # Erasure
```

## Stage 8: Backend Code Generation

### Purpose
Generate executable code in target language.

### Backend Interface

**Location:** `Compiler/Backend.hs`

All backends implement:

```haskell
data Backend = Backend
  { backendName :: String
  , options :: CommandLineOptions -> IO CommandLineOptions
  , preCompile :: CommandLineOptions -> TCM ()
  , postCompile :: ... -> TCM ()
  , compileDef :: ... -> Definition -> TCM ()
  , ...
  }
```

Agda has two main backends:

### 1. MAlonzo (Haskell Backend)

**Location:** `Compiler/MAlonzo/`

Generates Haskell code that's compiled with GHC.

**Example: Our addition**

Treeless:
```
_+_ : TTerm
```

Generated Haskell (simplified):
```haskell
module MAlonzo.Code.Test where

import MAlonzo.RTE (Name, d_Bool, ...)
import qualified Data.Nat as Data.Nat

d__plus__plus_ :: Data.Nat.T_Nat -> Data.Nat.T_Nat -> Data.Nat.T_Nat
d__plus__plus_ v0 v1
  = case v0 of
      Data.Nat.C_zero -> v1
      Data.Nat.C_suc v2 -> Data.Nat.C_suc (d__plus__plus_ v2 v1)
      _ -> error "unreachable"
```

**Process:**

1. **Convert names** (`MAlonzo/Encode.hs`)
   - Agda: `_+_`
   - Haskell: `d__plus__plus_` (mangled for Haskell syntax)

2. **Convert types** (`MAlonzo/HaskellTypes.hs`)
   - Map Agda types to Haskell types when possible
   - Use generic representation otherwise

3. **Generate code** (`MAlonzo/Compiler.hs`)
   - Convert case trees to Haskell case expressions
   - Handle primitives specially
   - Add strictness annotations

4. **Import RTE** (Runtime Environment)
   - `MAlonzo.RTE`: Runtime primitives
   - Shared across all compiled modules

**Key Files:**
```bash
src/full/Agda/Compiler/MAlonzo/Compiler.hs   # Main compiler
src/full/Agda/Compiler/MAlonzo/Pretty.hs     # Haskell pretty-printing
src/full/Agda/Compiler/MAlonzo/Encode.hs     # Name mangling
src/data/MAlonzo/src/                        # RTE source
```

### 2. JavaScript Backend

**Location:** `Compiler/JS/`

Generates JavaScript code.

**Example: Our addition**

Generated JavaScript (simplified):
```javascript
exports["_+_"] = function(v0) {
  return function(v1) {
    if (v0.tag === "zero") {
      return v1;
    } else if (v0.tag === "suc") {
      return { tag: "suc", fields: [exports["_+_"](v0.fields[0])(v1)] };
    } else {
      throw "unreachable";
    }
  };
};
```

**Process:**

1. **Convert to JS AST** (`JS/Syntax.hs`)
2. **Generate expressions** (`JS/Compiler.hs`)
   - Curried functions for partial application
   - Tagged objects for constructors
3. **Pretty-print** (`JS/Pretty.hs`)

**Key Files:**
```bash
src/full/Agda/Compiler/JS/Compiler.hs  # Main compiler
src/full/Agda/Compiler/JS/Syntax.hs    # JS AST
src/full/Agda/Compiler/JS/Pretty.hs    # JS pretty-printing
src/data/JS/                           # JS runtime
```

### Backend Selection

```bash
# Compile with MAlonzo (Haskell)
agda --compile MyFile.agda
# Produces: MAlonzo/Code/MyFile.hs → compiled with GHC → executable

# Compile with JS
agda --js MyFile.agda
# Produces: jAgda/MyFile.js → run with Node.js
```

### Code Exploration

```bash
src/full/Agda/Compiler/Backend.hs            # Backend interface
src/full/Agda/Compiler/Common.hs             # Shared utilities
src/full/Agda/Compiler/MAlonzo/Compiler.hs  # Haskell backend
src/full/Agda/Compiler/JS/Compiler.hs       # JS backend
```

## Putting It All Together

Let's trace **complete example** through the entire pipeline:

### Source Code

```agda
module Example where

data Bool : Set where
  true false : Bool

not : Bool → Bool
not true  = false
not false = true
```

### Stage-by-Stage

#### 1. Lexer/Parser
```
Tokens: [MODULE, ID "Example", WHERE, DATA, ID "Bool", COLON, SET, WHERE, ...]
↓
Concrete AST
```

#### 2. Concrete Syntax
```haskell
Module "Example"
  [ DataDecl "Bool" [] (El Set)
      [ Constructor "true"  []
      , Constructor "false" []
      ]
  , FunDef "not"
      (Pi [Dom (Def "Bool")] (Def "Bool"))
      [ Clause [ConP "true"]  (Con "false")
      , Clause [ConP "false"] (Con "true")
      ]
  ]
```

#### 3. Scope Checking
```
Resolves:
  "Bool" → Example.Bool
  "true" → Example.true
  "false" → Example.false
  "not" → Example.not
```

#### 4. Abstract Syntax
```haskell
Module (QName "Example")
  [ DataDef (QName "Example.Bool") ...
  , FunDef (QName "Example.not")
      (Pi [Dom (Def (QName "Example.Bool"))]
          (Def (QName "Example.Bool")))
      ...
  ]
```

#### 5. Type Checking

```
Check data Bool:
  ✓ Bool : Set
  ✓ true : Bool
  ✓ false : Bool

Check not:
  ✓ Type: Bool → Bool
  ✓ Clause 1: not true = false
    - Pattern: true : Bool
    - Body: false : Bool
  ✓ Clause 2: not false = true
    - Pattern: false : Bool
    - Body: true : Bool
  ✓ Coverage: {true, false} covers Bool
  ✓ Termination: non-recursive → trivially terminates
```

#### 6. Internal Syntax
```haskell
-- Data type
data Bool = true | false

-- Function (compiled clauses)
not : CompiledClauses
  = Case 0
      { conBranches =
          [ (true,  Done [] (Con false))
          , (false, Done [] (Con true))
          ]
      }
```

#### 7. Treeless
```haskell
TDef "not"
  (TCase 0
    [ TAlt (TACon "true"  0) (TCon "false")
    , TAlt (TACon "false" 0) (TCon "true")
    ])
```

#### 8. Backend (Haskell)
```haskell
module MAlonzo.Code.Example where

data T_Bool = C_true | C_false

d_not :: T_Bool -> T_Bool
d_not C_true  = C_false
d_not C_false = C_true
```

#### 8. Backend (JavaScript)
```javascript
exports.Bool_true = { tag: "true" };
exports.Bool_false = { tag: "false" };

exports.not = function(v0) {
  if (v0.tag === "true")  return exports.Bool_false;
  if (v0.tag === "false") return exports.Bool_true;
  throw "unreachable";
};
```

## Key Takeaways

1. **Multiple representations**: Each stage has its own AST type
2. **Explicit transformations**: Converting between stages is explicit
3. **Information flows downward**: Source info → Concrete → Abstract → Internal → Treeless → Target
4. **Types erased at end**: Treeless and backends don't need type information
5. **Optimization opportunities**: Each stage can optimize for its purpose

## Debugging the Pipeline

### See Concrete Syntax
```bash
agda --verbose=scope.decl:100 File.agda
```

### See Abstract Syntax
```bash
agda --verbose=scope:100 File.agda
```

### See Internal Syntax
```bash
agda --verbose=tc:100 File.agda
```

### See Treeless
```bash
agda --verbose=treeless:100 File.agda
```

### See Generated Code
```bash
# Haskell
agda --compile File.agda
cat MAlonzo/Code/File.hs

# JavaScript
agda --js File.agda
cat jAgda/File.js
```

## Next Steps

- **TYPE_CHECKING_GUIDE.md**: Deep dive into the type checker
- **BACKEND_TUTORIAL.md**: How to add a new backend
- **MODIFICATION_GUIDE.md**: Making changes to the pipeline

## References

- Type checking: `src/full/Agda/TypeChecking/`
- Syntax stages: `src/full/Agda/Syntax/`
- Compilation: `src/full/Agda/Compiler/`
- HACKING.md: Developer guide
