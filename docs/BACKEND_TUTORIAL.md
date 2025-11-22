# Agda Compiler Backends: A Complete Guide

This tutorial explains how Agda compiles code to executable programs through its backend system, focusing on the MAlonzo (Haskell) and JavaScript backends.

## Table of Contents

1. [Backend Architecture](#backend-architecture)
2. [Treeless Intermediate Representation](#treeless-intermediate-representation)
3. [MAlonzo: Haskell Backend](#malonzo-haskell-backend)
4. [JavaScript Backend](#javascript-backend)
5. [Backend Interface](#backend-interface)
6. [Adding a New Backend](#adding-a-new-backend)
7. [Compilation Process](#compilation-process)
8. [Optimization Passes](#optimization-passes)
9. [Primitives and FFI](#primitives-and-ffi)

## Backend Architecture

### Overview

Agda uses a **pluggable backend architecture**:

```
Internal Syntax (Type-checked)
         ↓
    [ToTreeless]
         ↓
  Treeless IR (Backend-agnostic)
         ↓
  [Optimizations]
         ↓
    [Backend.compile]
         ↓
  ┌──────┴──────┐
  ↓             ↓
MAlonzo         JS
(Haskell)   (JavaScript)
```

**Key Design Principles:**

1. **Separation of concerns**: Type checking separate from code generation
2. **Shared IR**: All backends use treeless IR
3. **Pluggable**: New backends implement standard interface
4. **Optimizations**: Backend-agnostic optimizations on treeless IR

### Why Treeless IR?

The **treeless intermediate representation** bridges the gap between Agda's internal syntax and target languages:

**Internal Syntax:**
- Has dependent types
- Has universe levels
- Has proof terms (irrelevant arguments)
- Has complex pattern matching

**Treeless IR:**
- No types (erased)
- No levels (erased)
- No proof terms (erased)
- Simple case expressions

**Target Languages:**
- Simple type systems (or untyped)
- No dependent types
- Need efficient execution

**Code Location:** `src/full/Agda/Compiler/`

## Treeless Intermediate Representation

### Treeless AST

**Definition:** `src/full/Agda/Syntax/Treeless.hs`

```haskell
data TTerm
  = TVar Int
      -- ^ de Bruijn variable
  | TPrim TPrim
      -- ^ Primitive operation
  | TDef QName
      -- ^ Defined function/constant
  | TApp TTerm [TTerm]
      -- ^ Application
  | TLam TTerm
      -- ^ Lambda (single argument)
  | TLit Literal
      -- ^ Literal value
  | TCon QName
      -- ^ Constructor
  | TLet TTerm TTerm
      -- ^ Let binding: let x = t1 in t2
  | TCase Int CaseInfo [TAlt] (Maybe TTerm)
      -- ^ Case: match arg N, with alternatives, optional default
  | TUnit
      -- ^ Unit value
  | TSort
      -- ^ Type (erased)
  | TErased
      -- ^ Erased argument
  | TError TError
      -- ^ Runtime error
  | TCoerce TTerm
      -- ^ Unsafe type coercion
```

### Case Alternatives

```haskell
data TAlt
  = TALit Literal TTerm
      -- ^ Match literal
  | TAGuard TTerm TTerm
      -- ^ Guard: if condition then body
  | TACon QName Int TTerm
      -- ^ Match constructor with arity
  | TAPlus QName Int TTerm
      -- ^ Match n+k pattern (literal + offset)
```

### Primitives

```haskell
data TPrim
  = PAdd | PSub | PMul | PQuot | PRem  -- Arithmetic
  | PGeq | PLt | PEqI                   -- Comparison
  | PIf                                  -- If-then-else
  | PSeq                                 -- Sequencing
  | ...
```

### Example

**Agda source:**

```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)
```

**Internal syntax (simplified):**

```haskell
Pi (Dom Nat) (Abs (Pi (Dom Nat) (Abs Nat)))
```

**Treeless IR:**

```haskell
TDef "_+"
  [ TCase 0                    -- Match on arg 0
      [ TACon "zero" 0 (TVar 1)  -- zero + n = n
      , TACon "suc" 1            -- suc m + n = suc (m + n)
          (TApp (TCon "suc")
                [TApp (TDef "_+") [TVar 0, TVar 1]])
      ]
      Nothing  -- No default case
  ]
```

**Key differences:**
- No type information
- De Bruijn indices for variables
- Simple case expression (not compiled clauses)
- Constructor arity explicit

### Conversion to Treeless

**Entry point:** `src/full/Agda/Compiler/ToTreeless.hs`

```haskell
toTreeless :: Term -> TCM TTerm
```

**Process:**

1. **Erase types**: Remove all type arguments
   ```haskell
   -- Before: id {A} x
   -- After:  id x
   ```

2. **Erase proofs**: Remove irrelevant arguments
   ```haskell
   -- Before: trustMe {A} {x} {y} (proof : x ≡ y)
   -- After:  trustMe
   ```

3. **Simplify patterns**: Convert compiled clauses to case trees
   ```haskell
   CompiledClauses → TCase
   ```

4. **Lambda lift**: Convert local definitions to top-level
   ```haskell
   -- Before: let f = λ x → x + n in f 5
   -- After:  (λ n x → x + n) n 5
   ```

5. **Inline primitives**: Replace primitives with TPrim
   ```haskell
   Def "primNatPlus" args → TPrim PAdd args
   ```

**Code Location:** `src/full/Agda/Compiler/ToTreeless.hs`

## MAlonzo: Haskell Backend

### Overview

**MAlonzo** compiles Agda to GHC Haskell, which is then compiled to native code.

**Location:** `src/full/Agda/Compiler/MAlonzo/`

**Files:**
- `Compiler.hs` - Main compilation logic
- `Encode.hs` - Name mangling
- `Pretty.hs` - Haskell code generation
- `HaskellTypes.hs` - Type mapping
- `Primitives.hs` - Primitive operations
- `Strict.hs` - Strictness annotations

### Name Mangling

Agda identifiers must be converted to valid Haskell identifiers:

**Rules:** `src/full/Agda/Compiler/MAlonzo/Encode.hs`

```haskell
-- Agda       →  Haskell
"_+_"        →  "d__plus__plus_"
"if_then_else_" → "d_if_then_else_"
"→"          →  "d_rarr_"
"suc"        →  "C_suc"  (constructor)
"Nat"        →  "T_Nat"  (type)
```

**Encoding:**
- Definitions: prefix `d_`
- Constructors: prefix `C_`
- Types: prefix `T_`
- Special chars encoded (e.g., `+` → `plus`)

### Code Generation

**Entry:** `src/full/Agda/Compiler/MAlonzo/Compiler.hs`

#### Step 1: Setup

```haskell
compile :: Interface -> TCM ()
compile mainI = do
  -- Create output directory
  liftIO $ createDirectoryIfMissing True "MAlonzo/Code"

  -- Compile all modules
  forM_ modules $ \m -> compileModule m

  -- Copy runtime
  copyRuntime

  -- Generate main function
  generateMain mainI
```

#### Step 2: Compile Module

```haskell
compileModule :: ModuleName -> TCM ()
compileModule m = do
  -- Get module interface
  iface <- getInterface m

  -- Generate imports
  imports <- generateImports m

  -- Compile each definition
  defs <- forM (iSignature iface) $ \(name, def) ->
    compileDef name def

  -- Pretty-print to Haskell
  let hsModule = HsModule
        { hsModuleName = encodeName m
        , hsImports = imports
        , hsDecls = defs
        }
  writeFile (moduleFile m) (prettyPrint hsModule)
```

#### Step 3: Compile Definition

```haskell
compileDef :: QName -> Definition -> TCM HsDecl
compileDef name def = case theDef def of
  Function { funTreeless = Just tless } -> do
    -- Convert treeless to Haskell
    hsBody <- treelessToHaskell tless
    return $ HsFunBind [HsMatch (encodeName name) [] hsBody]

  Datatype { dataCons = cons } -> do
    -- Generate datatype declaration
    hsCons <- mapM compileConstructor cons
    return $ HsDataDecl (encodeName name) [] hsCons

  Constructor {} ->
    -- Constructors are part of datatype
    return HsEmptyDecl

  _ -> return HsEmptyDecl
```

#### Step 4: Treeless to Haskell

```haskell
treelessToHaskell :: TTerm -> TCM HsExp
treelessToHaskell = \case
  TVar i ->
    return $ HsVar (mkVar i)

  TDef f ->
    return $ HsVar (encodeName f)

  TCon c ->
    return $ HsCon (encodeName c)

  TApp f args -> do
    f' <- treelessToHaskell f
    args' <- mapM treelessToHaskell args
    return $ foldl HsApp f' args'

  TLam body -> do
    body' <- treelessToHaskell body
    return $ HsLambda [mkVar 0] body'

  TLit lit ->
    return $ HsLit (encodeLiteral lit)

  TLet e1 e2 -> do
    e1' <- treelessToHaskell e1
    e2' <- treelessToHaskell e2
    return $ HsLet [HsPatBind (HsPVar $ mkVar 0) e1'] e2'

  TCase n _ alts mdef -> do
    scrutinee <- return $ HsVar (mkVar n)
    hsAlts <- mapM compileAlt alts
    hsDefault <- mapM treelessToHaskell mdef
    return $ HsCase scrutinee (hsAlts ++ maybeToList hsDefault)

  TPrim prim -> do
    return $ compilePrimitive prim

  TUnit -> return $ HsCon "HsUnit"
  TErased -> return $ HsCon "erased"
  TError err -> return $ HsApp (HsVar "error") (HsLit $ HsString $ show err)
  TCoerce e -> treelessToHaskell e  -- No-op in Haskell
```

#### Step 5: Compile Case Alternative

```haskell
compileAlt :: TAlt -> TCM HsAlt
compileAlt = \case
  TACon c ar body -> do
    let vars = map mkVar [0..ar-1]
    body' <- treelessToHaskell body
    return $ HsAlt (HsPApp (encodeName c) vars) body'

  TALit lit body -> do
    body' <- treelessToHaskell body
    return $ HsAlt (HsPLit $ encodeLiteral lit) body'

  TAGuard cond body -> do
    cond' <- treelessToHaskell cond
    body' <- treelessToHaskell body
    return $ HsGuardedAlt [(cond', body')]
```

### Example Compilation

**Agda:**

```agda
data Bool : Set where
  true false : Bool

not : Bool → Bool
not true  = false
not false = true
```

**Treeless:**

```haskell
-- Data type (represented as constructors)
C_true  :: T_Bool
C_false :: T_Bool

-- Function
d_not :: TCase 0
  [ TACon "true"  0 (TCon "false")
  , TACon "false" 0 (TCon "true")
  ]
```

**Generated Haskell:**

```haskell
module MAlonzo.Code.Example where

import MAlonzo.RTE (Name, ...)

-- Data type
data T_Bool = C_true | C_false

-- Function
d_not :: T_Bool -> T_Bool
d_not v0 = case v0 of
  C_true  -> C_false
  C_false -> C_true
  _       -> error "unreachable"
```

### Runtime Environment (RTE)

**Location:** `src/data/MAlonzo/src/`

The RTE provides:

1. **Primitive operations**: Integer arithmetic, equality, etc.
2. **Builtin types**: Integer, String, Char, etc.
3. **IO operations**: File I/O, FFI
4. **Error handling**: Runtime errors

**Key modules:**
- `MAlonzo.RTE` - Main runtime module
- `MAlonzo.RTE.Float` - Floating point operations
- `MAlonzo.RTE.IORef` - Mutable references

### Compilation and Linking

```bash
# Compile Agda to Haskell
agda --compile Main.agda

# This generates:
# - MAlonzo/Code/Main.hs
# - MAlonzo/Code/Agda/Builtin/Nat.hs
# - ... (all imported modules)

# GHC compiles to executable
ghc -o Main MAlonzo/Code/Main.hs

# Run
./Main
```

### Optimization: Strictness

MAlonzo can add strictness annotations:

```haskell
-- Without strictness
data T_Nat = C_zero | C_suc T_Nat

-- With strictness (using BangPatterns)
data T_Nat = C_zero | C_suc !T_Nat
```

Controlled by `{-# COMPILE AGDA PRAGMAS #-}`.

**Code Location:** `src/full/Agda/Compiler/MAlonzo/Strict.hs`

## JavaScript Backend

### Overview

**JavaScript backend** compiles Agda to JavaScript for execution in browsers or Node.js.

**Location:** `src/full/Agda/Compiler/JS/`

**Files:**
- `Compiler.hs` - Main compilation
- `Syntax.hs` - JavaScript AST
- `Pretty.hs` - JavaScript code generation

### JavaScript AST

**Definition:** `src/full/Agda/Compiler/JS/Syntax.hs`

```haskell
data Exp
  = Var   Name
  | Lit   Literal
  | Lam   [Name] Exp
  | App   Exp [Exp]
  | Obj   [(Name, Exp)]  -- Object literal
  | Arr   [Exp]          -- Array literal
  | Member Exp Name      -- Property access: obj.prop
  | Index Exp Exp        -- Array access: arr[i]
  | BinOp Op Exp Exp     -- Binary operator
  | If    Exp Exp Exp    -- if-then-else
  | ...

data Stmt
  = Decl Name (Maybe Exp)
  | Assign Name Exp
  | Return Exp
  | IfStmt Exp [Stmt] [Stmt]
  | While Exp [Stmt]
  | ...
```

### Code Generation

#### Step 1: Module Setup

```haskell
compileModule :: ModuleName -> TCM JSModule
compileModule m = do
  iface <- getInterface m

  -- Generate exports
  exports <- generateExports m

  -- Compile definitions
  defs <- forM (iSignature iface) $ \(name, def) ->
    compileJSDef name def

  return $ JSModule
    { jsModuleName = m
    , jsExports = exports
    , jsDecls = defs
    }
```

#### Step 2: Compile Definition

```haskell
compileJSDef :: QName -> Definition -> TCM JSDecl
compileJSDef name def = case theDef def of
  Function { funTreeless = Just tless } -> do
    body <- treelessToJS tless
    return $ JSFunDecl (encodeName name) body

  Datatype {} ->
    -- Data types represented as tagged objects
    return JSEmptyDecl

  Constructor { conData = d, conPars = pars } -> do
    -- Constructor function
    let arity = conArity def - pars
    return $ JSConDecl (encodeName name) d arity

  _ -> return JSEmptyDecl
```

#### Step 3: Treeless to JavaScript

```haskell
treelessToJS :: TTerm -> TCM JSExp
treelessToJS = \case
  TVar i ->
    return $ Var (varName i)

  TDef f ->
    return $ Var (jsName f)

  TCon c ->
    -- Constructors as tagged objects
    return $ Var (jsName c)

  TApp f args -> do
    f' <- treelessToJS f
    args' <- mapM treelessToJS args
    return $ curriedApp f' args'

  TLam body -> do
    body' <- treelessToJS body
    return $ Lam [varName 0] (Return body')

  TLit lit ->
    return $ Lit (jsLiteral lit)

  TLet e1 e2 -> do
    e1' <- treelessToJS e1
    e2' <- treelessToJS e2
    return $ letExpr (varName 0) e1' e2'

  TCase n _ alts mdef -> do
    let scrut = Var (varName n)
    alts' <- mapM compileJSAlt alts
    def' <- mapM treelessToJS mdef
    return $ caseExpr scrut alts' def'

  TPrim prim ->
    return $ compileJSPrimitive prim

  TUnit -> return $ Obj []
  TErased -> return $ Obj []  -- Erased as empty object
  TError err -> return $ App (Var "error") [Lit $ String $ show err]
  TCoerce e -> treelessToJS e
```

#### Step 4: Curried Application

JavaScript doesn't have currying, so we simulate it:

```haskell
curriedApp :: JSExp -> [JSExp] -> JSExp
curriedApp f [] = f
curriedApp f (x:xs) = curriedApp (App f [x]) xs
```

Generated code:

```javascript
// Agda: f x y z
// JS:   f(x)(y)(z)
```

#### Step 5: Case Expression

```haskell
caseExpr :: JSExp -> [JSAlt] -> Maybe JSExp -> JSExp
caseExpr scrut alts mdef =
  -- Use if-else chain
  foldr mkIf (fromMaybe (App (Var "error") [Lit $ String "incomplete pattern"]) mdef) alts
  where
    mkIf (cond, body) els = If cond body els
```

### Constructors

Constructors become **tagged objects**:

```javascript
// Agda: data Bool where true false

exports["Bool_true"] = { tag: "true" };
exports["Bool_false"] = { tag: "false" };

// Agda: data Nat where zero | suc Nat

exports["Nat_zero"] = { tag: "zero" };
exports["Nat_suc"] = function(x0) {
  return { tag: "suc", fields: [x0] };
};
```

### Example Compilation

**Agda:**

```agda
not : Bool → Bool
not true  = false
not false = true
```

**Generated JavaScript:**

```javascript
exports["not"] = function(v0) {
  if (v0.tag === "true") {
    return exports["Bool_false"];
  } else if (v0.tag === "false") {
    return exports["Bool_true"];
  } else {
    throw "incomplete pattern";
  }
};
```

### Runtime Library

**Location:** `src/data/JS/`

Provides:
- `agda-rts.js` - Runtime support (primitives, etc.)
- Used by all generated JavaScript

### Compilation

```bash
# Compile to JavaScript
agda --js Main.agda

# Generates:
# - jAgda/Main.js
# - jAgda/Agda.Builtin.Nat.js
# - ... (all modules)

# Run with Node.js
node jAgda/Main.js
```

## Backend Interface

### Abstract Interface

**Location:** `src/full/Agda/Compiler/Backend.hs`

All backends implement the `Backend` interface:

```haskell
data Backend = Backend
  { backendName :: String
      -- ^ Name of backend (e.g., "MAlonzo", "JS")

  , backendVersion :: Maybe String
      -- ^ Optional version string

  , options :: CommandLineOptions -> IO CommandLineOptions
      -- ^ Process backend-specific options

  , commandLineFlags :: [OptDescr (Flag CommandLineOptions)]
      -- ^ Backend-specific command-line flags

  , isEnabled :: CommandLineOptions -> Bool
      -- ^ Is this backend enabled?

  , preCompile :: CommandLineOptions -> TCM ()
      -- ^ Called before compilation starts

  , preModule :: ModuleName -> FilePath -> TCM ()
      -- ^ Called before each module

  , compileDef :: QName -> Definition -> TCM ()
      -- ^ Compile a single definition

  , postModule :: ModuleName -> FilePath -> TCM ()
      -- ^ Called after each module

  , postCompile :: CommandLineOptions -> IsMain -> ModuleToSource -> TCM ()
      -- ^ Called after all compilation

  , scopeCheckingSuffices :: Bool
      -- ^ Can skip type checking? (usually False)

  , mayEraseType :: QName -> TCM Bool
      -- ^ Can erase this type?
  }
```

### Backend Lifecycle

```
1. options            Parse command-line options
2. isEnabled          Check if backend should run
3. preCompile         Setup (create directories, etc.)
4. For each module:
   a. preModule       Module setup
   b. compileDef      Compile each definition
   c. postModule      Module finalization
5. postCompile        Generate main, link, etc.
```

## Adding a New Backend

### Step 1: Define Backend Module

Create `src/full/Agda/Compiler/MyBackend/Compiler.hs`:

```haskell
module Agda.Compiler.MyBackend.Compiler where

import Agda.Compiler.Backend
import Agda.Compiler.ToTreeless
import Agda.Syntax.Treeless

myBackend :: Backend
myBackend = Backend
  { backendName = "MyBackend"
  , backendVersion = Just "1.0"
  , options = return  -- No special options
  , commandLineFlags = []
  , isEnabled = optMyBackend . optFlags
  , preCompile = preCompileMy
  , preModule = preModuleMy
  , compileDef = compileDefMy
  , postModule = postModuleMy
  , postCompile = postCompileMy
  , scopeCheckingSuffices = False
  , mayEraseType = const $ return True
  }
```

### Step 2: Implement Compilation

```haskell
preCompileMy :: CommandLineOptions -> TCM ()
preCompileMy opts = liftIO $ do
  -- Create output directory
  createDirectoryIfMissing True "MyBackend/Output"

compileDefMy :: QName -> Definition -> TCM ()
compileDefMy name def = case theDef def of
  Function { funTreeless = Just tless } -> do
    -- Convert treeless to your target language
    targetCode <- treelessToTarget tless
    -- Emit code
    emitCode name targetCode

  Datatype { dataCons = cons } -> do
    -- Handle datatype
    emitDatatype name cons

  _ -> return ()

treelessToTarget :: TTerm -> TCM TargetCode
treelessToTarget tterm = case tterm of
  TVar i -> ...
  TDef f -> ...
  ...
```

### Step 3: Register Backend

In `src/full/Agda/Compiler/Backend.hs`:

```haskell
import qualified Agda.Compiler.MyBackend.Compiler as My

allBackends :: [Backend]
allBackends =
  [ ghcBackend
  , jsBackend
  , My.myBackend  -- Add your backend
  ]
```

### Step 4: Add Command-Line Flag

In `src/full/Agda/Interaction/Options.hs`:

```haskell
data CommandLineOptions = Options
  { ...
  , optMyBackend :: Bool
  }

options :: [OptDescr (Flag CommandLineOptions)]
options =
  [ ...
  , Option [] ["mybackend"] (NoArg myBackendFlag)
      "compile using MyBackend"
  ]

myBackendFlag :: Flag CommandLineOptions
myBackendFlag o = return $ o { optMyBackend = True }
```

### Step 5: Test

```bash
# Rebuild Agda with your backend
cabal build

# Test
agda --mybackend Test.agda
```

## Compilation Process

### Full Pipeline

```
1. Parse           → Concrete syntax
2. Scope check     → Abstract syntax
3. Type check      → Internal syntax
4. [Backend hook]  → Backend registered
5. To treeless     → Treeless IR
6. Optimize        → Optimized treeless
7. Backend compile → Target code
8. Link/Execute    → Executable
```

### Optimization Passes

**Location:** `src/full/Agda/Compiler/Treeless/`

Applied before backend compilation:

1. **Simplify** (`Simplify.hs`)
   - Constant folding
   - Dead code elimination
   - Inline small functions
   - β-reduction

2. **Erase** (`Erase.hs`)
   - Remove unused bindings
   - Erase type arguments
   - Erase proof terms

3. **Lambda lifting** (`LambdaLift.hs`)
   - Convert local functions to top-level

4. **Eliminate literal patterns** (`EliminateLiteralPatterns.hs`)
   - Convert to guards

5. **AsPatterns** (`AsPatterns.hs`)
   - Handle @-patterns

6. **Guards to prims** (`GuardsToPrims.hs`)
   - Convert guards to primitive if-then-else

### Controlling Optimizations

```agda
{-# OPTIONS --no-fast-reduce #-}  -- Disable fast reduction
{-# OPTIONS --no-forcing #-}      -- Disable forcing analysis
```

## Primitives and FFI

### Built-in Primitives

Agda provides built-in operations:

```agda
postulate
  primNatPlus : Nat → Nat → Nat
  primNatMinus : Nat → Nat → Nat
  primNatTimes : Nat → Nat → Nat
  ...
```

These are compiled to efficient target code:

**MAlonzo:**
```haskell
d_primNatPlus :: Integer -> Integer -> Integer
d_primNatPlus = (+)
```

**JavaScript:**
```javascript
exports["primNatPlus"] = function(x) {
  return function(y) {
    return x + y;
  };
};
```

### Foreign Function Interface (FFI)

#### Haskell FFI

```agda
{-# FOREIGN GHC import Data.Text #-}

postulate
  Text : Set
  pack : String → Text

{-# COMPILE GHC Text = type Data.Text.Text #-}
{-# COMPILE GHC pack = Data.Text.pack #-}
```

Generated Haskell:
```haskell
import Data.Text

type T_Text = Data.Text.Text

d_pack :: Text -> Data.Text.Text
d_pack = Data.Text.pack
```

#### JavaScript FFI

```agda
{-# FOREIGN JS
  var myJSFunction = function(x) { return x + 1; };
#-}

postulate
  myJSFunction : Nat → Nat

{-# COMPILE JS myJSFunction = myJSFunction #-}
```

Generated JavaScript:
```javascript
var myJSFunction = function(x) { return x + 1; };

exports["myJSFunction"] = myJSFunction;
```

### Defining Primitives

In `src/full/Agda/TypeChecking/Primitive.hs`:

```haskell
primitiveFunctions :: [(String, PrimImpl)]
primitiveFunctions =
  [ ("primNatPlus", PrimImpl { ... })
  , ("primShowNat", PrimImpl { ... })
  , ...
  ]
```

## Summary

**Key Points:**

1. **Treeless IR** is the common intermediate representation
2. **MAlonzo** generates Haskell for native compilation
3. **JavaScript** backend generates JS for browsers/Node
4. **Backend interface** allows pluggable backends
5. **Optimizations** applied at treeless level
6. **FFI** allows interfacing with target language

**Code Structure:**

```
Compiler/
├── Backend.hs           # Backend interface
├── ToTreeless.hs        # Internal → Treeless
├── Treeless/            # Optimizations
│   ├── Simplify.hs
│   ├── Erase.hs
│   └── ...
├── MAlonzo/             # Haskell backend
│   ├── Compiler.hs
│   ├── Encode.hs
│   ├── Pretty.hs
│   └── ...
└── JS/                  # JavaScript backend
    ├── Compiler.hs
    ├── Syntax.hs
    └── Pretty.hs
```

**Next Steps:**

- Read **MODIFICATION_GUIDE.md** to learn how to extend backends
- Explore `src/full/Agda/Compiler/` for implementation details
- Try adding a simple backend for a new target language

Happy compiling!
