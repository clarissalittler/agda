# Guide to Modifying the Agda Codebase

This guide provides step-by-step instructions for common modifications to the Agda codebase. Each section includes the files you'll need to modify and example code.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Adding New Syntax](#adding-new-syntax)
3. [Adding Type Checking Rules](#adding-type-checking-rules)
4. [Adding Built-in Types and Functions](#adding-built-in-types-and-functions)
5. [Adding Primitives](#adding-primitives)
6. [Modifying Error Messages](#modifying-error-messages)
7. [Adding IDE Features](#adding-ide-features)
8. [Adding Backend Features](#adding-backend-features)
9. [Adding Command-Line Options](#adding-command-line-options)
10. [Testing Your Changes](#testing-your-changes)
11. [Debugging Tips](#debugging-tips)

## Getting Started

### Development Setup

```bash
# Clone the repository
git clone https://github.com/agda/agda.git
cd agda

# Build with Cabal
cabal configure
cabal build

# Or use Stack
stack build

# Or for quick iteration during development
make quick-install
```

### Development Workflow

1. **Make changes** to source files
2. **Rebuild** with `cabal build` or `make quick-install`
3. **Test** your changes
4. **Run test suite** with `make test`
5. **Submit PR** when ready

### Key Files to Know

- **HACKING.md** - Developer guide
- **CHANGELOG.md** - Record of changes
- **src/full/Agda/** - Main source code
- **test/** - Test suite
- **doc/** - Documentation

## Adding New Syntax

### Example: Adding a `with` Expression

Let's add a `with` expression that evaluates a term before substituting it.

#### Step 1: Add to Concrete Syntax

**File:** `src/full/Agda/Syntax/Concrete.hs`

```haskell
data Expr
  = ...
  | With Range Expr Name Expr
      -- ^ with e as x in body
```

#### Step 2: Add to Parser

**File:** `src/full/Agda/Syntax/Parser/Parser.y`

```yacc
Expr : ...
     | 'with' Expr 'as' Name 'in' Expr  { With (getRange $1) $2 $4 $6 }
```

**File:** `src/full/Agda/Syntax/Parser/Lexer.x` (if adding keywords)

```lex
tokens :-
  ...
  with                   { keyword KwWith }
  as                     { keyword KwAs }
```

#### Step 3: Add to Abstract Syntax

**File:** `src/full/Agda/Syntax/Abstract.hs`

```haskell
data Expr
  = ...
  | With ExprInfo Expr Name Expr
      -- ^ with e as x in body
```

#### Step 4: Add Translation (Concrete → Abstract)

**File:** `src/full/Agda/Syntax/Translation/ConcreteToAbstract.hs`

```haskell
instance ToAbstract C.Expr A.Expr where
  toAbstract = \case
    ...
    C.With r e x body -> do
      e' <- toAbstract e
      x' <- toAbstract (C.mkBinder_ x)
      body' <- bindVariable x' $ toAbstract body
      return $ A.With (ExprRange r) e' x' body'
```

#### Step 5: Add Pretty Printing

**File:** `src/full/Agda/Syntax/Abstract/Pretty.hs`

```haskell
prettyA (With _ e x body) =
  sep [ text "with" <+> prettyA e <+> text "as" <+> prettyA x <+> text "in"
      , prettyA body
      ]
```

#### Step 6: Add to Internal Syntax (if needed)

**File:** `src/full/Agda/Syntax/Internal.hs`

If the construct remains in internal syntax:

```haskell
data Term
  = ...
  | With Term (Abs Term)
      -- ^ with e in body (x is in Abs)
```

Or desugar it during type checking.

#### Step 7: Add Type Checking Rule

**File:** `src/full/Agda/TypeChecking/Rules/Term.hs`

```haskell
checkExpr (A.With _ e x body) expectedType = do
  -- Infer type of e
  (e', eType) <- inferExpr e
  -- Bind x with type eType
  addContext x (defaultDom eType) $ do
    -- Check body
    body' <- checkExpr body expectedType
    -- Desugar to let or inline
    return $ Let (defaultArgInfo) (Bind $ Abs (unBind x) e') body'
```

#### Step 8: Add Tests

**File:** `test/Succeed/WithExpression.agda`

```agda
module WithExpression where

test1 : Nat
test1 = with 5 as x in x + x

test2 : Nat → Nat
test2 n = with n + n as m in m * 2
```

**Summary:**

1. Concrete syntax (`Syntax/Concrete.hs`)
2. Parser (`Syntax/Parser/Parser.y`, `Lexer.x`)
3. Abstract syntax (`Syntax/Abstract.hs`)
4. Translation (`Translation/ConcreteToAbstract.hs`)
5. Pretty printing (`Abstract/Pretty.hs`)
6. Type checking (`TypeChecking/Rules/Term.hs`)
7. Tests (`test/Succeed/`)

## Adding Type Checking Rules

### Example: Adding Support for Sized Types (Simplified)

#### Step 1: Add Internal Representation

**File:** `src/full/Agda/Syntax/Internal.hs`

```haskell
data Term
  = ...
  | SizeLt Term  -- Term is strictly smaller than another
```

#### Step 2: Add Type Checking Logic

**File:** `src/full/Agda/TypeChecking/Rules/Term.hs`

```haskell
checkSizeLt :: Term -> Type -> TCM Term
checkSizeLt t expectedType = do
  -- Check that expectedType is a size type
  isSize expectedType
  -- Check that t is a size
  t' <- checkExpr t expectedType
  -- Return size<t
  return $ SizeLt t'
```

#### Step 3: Add Constraint Solving

**File:** `src/full/Agda/TypeChecking/Constraints.hs`

```haskell
solveConstraint (ValueCmp CmpLeq sizeType (SizeLt t1) t2) = do
  -- t1 < t2
  -- Check structurally smaller
  checkStructurallySmaller t1 t2
```

#### Step 4: Add to Signature

**File:** `src/full/Agda/TypeChecking/Monad/Signature.hs`

Add size information to definitions if needed.

## Adding Built-in Types and Functions

### Example: Adding BUILT-IN FLOAT

#### Step 1: Define in Agda Library

**File:** `src/data/lib/prim/Agda/Builtin/Float.agda`

```agda
module Agda.Builtin.Float where

postulate Float : Set

{-# BUILTIN FLOAT Float #-}

postulate
  primFloatPlus  : Float → Float → Float
  primFloatMinus : Float → Float → Float
  primFloatTimes : Float → Float → Float
  primFloatDiv   : Float → Float → Float

{-# BUILTIN FLOATPLUS  primFloatPlus #-}
{-# BUILTIN FLOATMINUS primFloatMinus #-}
{-# BUILTIN FLOATTIMES primFloatTimes #-}
{-# BUILTIN FLOATDIV   primFloatDiv #-}
```

#### Step 2: Register Builtin

**File:** `src/full/Agda/Syntax/Builtin.hs`

```haskell
data SomeBuiltin
  = ...
  | BuiltinFloat
  | BuiltinFloatPlus
  | BuiltinFloatMinus
  | BuiltinFloatTimes
  | BuiltinFloatDiv

builtinDescriptions :: [(String, BuiltinInfo)]
builtinDescriptions =
  [ ...
  , ("FLOAT", BuiltinInfo
      { builtinName = BuiltinFloat
      , builtinKind = BuiltinDatatype
      })
  , ("FLOATPLUS", BuiltinInfo
      { builtinName = BuiltinFloatPlus
      , builtinKind = BuiltinPrimitive
      })
  ...
  ]
```

#### Step 3: Add Literal Support

**File:** `src/full/Agda/Syntax/Literal.hs`

```haskell
data Literal
  = LitNat Integer
  | LitFloat Double
  | ...

instance Pretty Literal where
  pretty (LitFloat f) = text (show f)
  ...
```

#### Step 4: Add Parser Support

**File:** `src/full/Agda/Syntax/Parser/Lexer.x`

```lex
$digit = [0-9]

tokens :-
  ...
  $digit+ \. $digit+ ([eE] [\+\-]? $digit+)?  { floatLiteral }
```

**File:** `src/full/Agda/Syntax/Parser/Parser.y`

```yacc
Literal : ...
        | FLOAT  { Lit noRange (LitFloat $1) }
```

#### Step 5: Add Type Checking

**File:** `src/full/Agda/TypeChecking/Rules/Term.hs`

```haskell
checkExpr (Lit r (LitFloat f)) expectedType = do
  -- Get FLOAT type
  floatType <- getBuiltin' BuiltinFloat
  -- Check against expected type
  compareType floatType expectedType
  return $ Lit (LitFloat f)
```

#### Step 6: Add Backend Support

**MAlonzo (Haskell):**

**File:** `src/full/Agda/Compiler/MAlonzo/Primitives.hs`

```haskell
primitives :: [(String, String)]
primitives =
  [ ...
  , ("primFloatPlus", "(Prelude.+)")
  , ("primFloatMinus", "(Prelude.-)")
  , ("primFloatTimes", "(Prelude.*)")
  , ("primFloatDiv", "(Prelude./)")
  ]
```

**JavaScript:**

**File:** `src/full/Agda/Compiler/JS/Primitives.hs`

```haskell
primitives :: [(String, String)]
primitives =
  [ ...
  , ("primFloatPlus", "function(x) { return function(y) { return x + y; }; }")
  , ...
  ]
```

#### Step 7: Add Tests

**File:** `test/Succeed/Float.agda`

```agda
module Float where

open import Agda.Builtin.Float

test : Float
test = primFloatPlus 1.5 2.3
```

## Adding Primitives

### Example: Adding primStringConcat

#### Step 1: Define in Builtin Module

**File:** `src/data/lib/prim/Agda/Builtin/String.agda`

```agda
postulate primStringConcat : String → String → String

{-# BUILTIN STRINGCONCAT primStringConcat #-}
```

#### Step 2: Register Primitive

**File:** `src/full/Agda/TypeChecking/Primitive.hs`

```haskell
primitiveFunctions :: [(String, PrimImpl)]
primitiveFunctions =
  [ ...
  , ("primStringConcat", mkPrimFun2 stringConcat)
  ]

stringConcat :: Term -> Term -> ReduceM Term
stringConcat (Lit (LitString s1)) (Lit (LitString s2)) =
  return $ Lit $ LitString (s1 <> s2)
stringConcat _ _ = return $ DontCare  -- Stuck
```

#### Step 3: Add to Treeless

**File:** `src/full/Agda/Compiler/ToTreeless.hs`

```haskell
-- If it should be a primitive operation in treeless
toPrim "primStringConcat" = Just PStringConcat
```

#### Step 4: Backend Implementation

**MAlonzo:**

```haskell
-- In primitives mapping
, ("primStringConcat", "Data.Text.append")
```

**JavaScript:**

```javascript
// In JS runtime
exports["primStringConcat"] = function(x) {
  return function(y) {
    return x + y;
  };
};
```

## Modifying Error Messages

### Example: Improving Type Mismatch Errors

#### Step 1: Define Error Type

**File:** `src/full/Agda/TypeChecking/Monad/Base.hs`

```haskell
data TypeError
  = ...
  | TypeMismatch
      { expectedType :: Type
      , actualType   :: Type
      , term         :: Term
      , context      :: Context
      }
```

#### Step 2: Throw Error

**File:** `src/full/Agda/TypeChecking/Conversion.hs`

```haskell
compareType :: Type -> Type -> TCM ()
compareType expected actual = do
  ctx <- getContext
  unlessM (equalType expected actual) $ do
    typeError $ TypeMismatch expected actual (MetaV 0 []) ctx
```

#### Step 3: Format Error Message

**File:** `src/full/Agda/TypeChecking/Errors.hs`

```haskell
prettyTCError :: TCError -> TCM Doc
prettyTCError err = case err of
  ...
  TypeMismatch expected actual term ctx -> do
    expected' <- prettyTCM expected
    actual'   <- prettyTCM actual
    term'     <- prettyTCM term
    return $ vcat
      [ text "Type mismatch:"
      , nest 2 $ vcat
          [ text "Expected type:" <+> expected'
          , text "Actual type:  " <+> actual'
          , text "When checking:" <+> term'
          ]
      , text "In context:"
      , nest 2 $ prettyContext ctx
      ]
```

#### Step 4: Add Color/Highlighting

**File:** `src/full/Agda/TypeChecking/Pretty.hs`

```haskell
-- Use ANSI colors
import Agda.Syntax.Common.Pretty.ANSI

prettyError :: TypeError -> TCM Doc
prettyError (TypeMismatch expected actual _ _) = do
  expected' <- prettyTCM expected
  actual'   <- prettyTCM actual
  return $ vcat
    [ colorError $ text "Type mismatch"
    , text "Expected:" <+> colorExpected expected'
    , text "Actual:  " <+> colorActual actual'
    ]
  where
    colorError = color Red
    colorExpected = color Green
    colorActual = color Blue
```

## Adding IDE Features

### Example: Adding "Show Type Signature" Command

#### Step 1: Define Command

**File:** `src/full/Agda/Interaction/Command.hs`

```haskell
data Command
  = ...
  | CmdShowTypeSig
      { cmdRange :: Range
      , cmdName  :: String
      }
```

#### Step 2: Add to Command Parser

**File:** `src/full/Agda/Interaction/CommandLine.hs`

```haskell
parseCommand :: String -> Maybe Command
parseCommand s = case words s of
  ...
  ["show", "type", name] -> Just $ CmdShowTypeSig noRange name
  ...
```

#### Step 3: Implement Command

**File:** `src/full/Agda/Interaction/BasicOps.hs`

```haskell
showTypeSig :: String -> TCM Doc
showTypeSig name = do
  -- Resolve name
  qname <- resolveName name
  -- Get definition
  def <- getConstInfo qname
  -- Pretty print type
  prettyTCM (defType def)
```

#### Step 4: Add to Interaction Loop

**File:** `src/full/Agda/Interaction/InteractionTop.hs`

```haskell
handleCommand :: Command -> TCM Response
handleCommand = \case
  ...
  CmdShowTypeSig _ name -> do
    sig <- showTypeSig name
    return $ ResponseShowTypeSig sig
```

#### Step 5: Emacs Mode Integration

**File:** `src/data/emacs-mode/agda2-mode.el`

```elisp
(defun agda2-show-type-sig ()
  "Show type signature of name at point."
  (interactive)
  (let ((name (thing-at-point 'symbol)))
    (agda2-go t `(cmd_show_type_sig ,name))))
```

#### Step 6: JSON API

**File:** `src/full/Agda/Interaction/JSONTop.hs`

```haskell
-- Add to JSON command handling
handleJSONCommand cmd = case cmd of
  ...
  "show_type_sig" -> do
    let name = lookupField "name" cmd
    sig <- showTypeSig name
    returnJSON $ object ["type_sig" .= show sig]
```

## Adding Backend Features

### Example: Adding Inline Annotations to MAlonzo

#### Step 1: Add Pragma

**File:** `src/full/Agda/Syntax/Concrete.hs`

```haskell
data Pragma
  = ...
  | InlinePragma Range QName Bool
      -- ^ {-# INLINE f #-} or {-# NOINLINE f #-}
```

#### Step 2: Parser

**File:** `src/full/Agda/Syntax/Parser/Parser.y`

```yacc
Pragma : ...
       | '{-#' 'INLINE' QName '#-}'    { InlinePragma $1 $3 True }
       | '{-#' 'NOINLINE' QName '#-}'  { InlinePragma $1 $3 False }
```

#### Step 3: Store in Definition

**File:** `src/full/Agda/Syntax/Internal.hs`

```haskell
data Defn
  = Function
      { ...
      , funInline :: Maybe Bool
          -- ^ Just True for INLINE, Just False for NOINLINE, Nothing for default
      }
```

#### Step 4: Type Checking

**File:** `src/full/Agda/TypeChecking/Rules/Decl.hs`

```haskell
checkPragma (InlinePragma _ name inline) = do
  def <- getConstInfo name
  modifySignature $ updateDefinition name $ \def ->
    def { theDef = setInline inline (theDef def) }
  where
    setInline i (Function { funInline = _ } -> Function { funInline = Just i }
    setInline _ d = d
```

#### Step 5: Backend Use

**File:** `src/full/Agda/Compiler/MAlonzo/Compiler.hs`

```haskell
compileDef name def = do
  let inline = case theDef def of
        Function { funInline = Just True } -> True
        _ -> False

  if inline
    then addPragma name "{-# INLINE #-}"
    else return ()

  ...
```

## Adding Command-Line Options

### Example: Adding --my-feature Flag

#### Step 1: Add to Options Type

**File:** `src/full/Agda/Interaction/Options.hs`

```haskell
data CommandLineOptions = Options
  { ...
  , optMyFeature :: Bool
  }

defaultOptions :: CommandLineOptions
defaultOptions = Options
  { ...
  , optMyFeature = False
  }
```

#### Step 2: Add Flag Parser

**File:** `src/full/Agda/Interaction/Options.hs`

```haskell
options :: [OptDescr (Flag CommandLineOptions)]
options =
  [ ...
  , Option [] ["my-feature"] (NoArg myFeatureFlag)
      "Enable my experimental feature"
  ]

myFeatureFlag :: Flag CommandLineOptions
myFeatureFlag o = return $ o { optMyFeature = True }
```

#### Step 3: Use in Code

**File:** Anywhere in TCM

```haskell
whenM (optMyFeature <$> pragmaOptions) $ do
  -- Feature is enabled
  doMyFeature
```

#### Step 4: Add to Help Text

Help text is automatically generated from `OptDescr` descriptions.

#### Step 5: Add Tests

**File:** `test/Succeed/MyFeature.agda`

```agda
{-# OPTIONS --my-feature #-}

module MyFeature where

-- Test code here
```

**File:** `test/Fail/MyFeatureDisabled.agda`

```agda
-- No --my-feature flag

module MyFeatureDisabled where

-- Should fail without flag
```

## Testing Your Changes

### Running Tests

```bash
# Run all tests
make test

# Run specific test
make test AGDA_TESTS=Succeed/MyTest.agda

# Run test category
make test AGDA_TESTS=Succeed/

# Run with specific GHC
make test GHC_VERSION=9.4.8
```

### Writing Tests

#### Success Test

**File:** `test/Succeed/MyFeature.agda`

```agda
module MyFeature where

-- Code that should type check

data Nat : Set where
  zero : Nat
  suc : Nat → Nat
```

#### Failure Test

**File:** `test/Fail/MyError.agda`

```agda
module MyError where

-- Code that should fail type checking

bad : Nat
bad = "not a nat"  -- Should fail
```

**File:** `test/Fail/MyError.err` (expected error)

```
Type mismatch:
Expected: Nat
Actual:   String
```

#### Interactive Test

**File:** `test/interaction/MyInteraction.agda`

```agda
module MyInteraction where

-- Holes for testing interaction
test : Nat
test = {!!}
```

**File:** `test/interaction/MyInteraction.in`

```
top_command (cmd_load "MyInteraction.agda" [])
goal_command (cmd_refine {!!})
```

### Debugging Tests

```bash
# Run test with verbose output
make test AGDA_TESTS=MyTest.agda AGDA_ARGS="--verbose=10"

# Run test with specific Agda binary
make test AGDA_BIN=/path/to/agda

# Keep test artifacts
make test AGDA_TESTS=MyTest.agda AGDA_ARGS="--keep-going"
```

## Debugging Tips

### Verbose Output

```bash
# General debugging
agda --verbose=10 File.agda

# Specific component
agda --verbose=tc:100 File.agda          # Type checking
agda --verbose=tc.meta:100 File.agda     # Meta-variables
agda --verbose=tc.conv:100 File.agda     # Conversion
agda --verbose=scope:100 File.agda       # Scope checking
agda --verbose=import:100 File.agda      # Imports
```

### Debug Printing

**In Haskell code:**

```haskell
import Agda.Utils.Debug

debugPrint "my.feature" 10 $ text "Debug message" <+> prettyTCM term
```

**Run with:**

```bash
agda --verbose=my.feature:10 File.agda
```

### Tracing

```haskell
import Agda.Utils.Trace

traceCall (CheckExpr expr expectedType) $ do
  -- Type checking code
  ...
```

### Using GHCi

```bash
# Start GHCi with Agda loaded
cabal repl

# Load type checker
:m + Agda.TypeChecking.Monad.Base

# Test function
> runTCM someFunction
```

### Assertions and Impossible Cases

```haskell
import Agda.Utils.Impossible

-- For cases that should never happen
case x of
  Just y -> ...
  Nothing -> __IMPOSSIBLE__

-- For cases that indicate bugs
when (impossible condition) $
  __IMPOSSIBLE_VERBOSE__ "This should never happen because ..."
```

### Profiling

```bash
# Build with profiling
cabal configure --enable-profiling
cabal build

# Run with profiling
agda +RTS -p -RTS File.agda

# View profile
cat agda.prof
```

## Best Practices

### Code Style

1. **Follow Haskell style guide** (linked in HACKING.md)
2. **Use explicit types** for top-level functions
3. **Add Haddock comments** for public API
4. **Keep lines under 80 characters** where reasonable
5. **Use lenses** for record access

### Documentation

1. **Update CHANGELOG.md** for user-visible changes
2. **Add/update Haddock comments** for modified functions
3. **Update user manual** if adding features
4. **Add tests** for all new functionality

### Testing

1. **Write tests first** (TDD when possible)
2. **Test both success and failure** cases
3. **Test edge cases**
4. **Test interaction** for IDE features
5. **Run full test suite** before submitting PR

### Git Workflow

1. **Create feature branch** from `master`
2. **Make atomic commits** with clear messages
3. **Keep commits focused** on single change
4. **Rebase before PR** if needed
5. **Respond to PR review** promptly

## Common Pitfalls

### 1. Forgetting to Update All Syntax Levels

When adding syntax:
- ✓ Concrete
- ✓ Abstract
- ✓ Internal (if applicable)
- ✓ Treeless (if applicable)

### 2. Not Handling All Cases

Always handle:
- Meta-variables
- Blocked terms
- Eta-expansion
- Level polymorphism

### 3. Breaking Backward Compatibility

- Don't break existing Agda code
- Add flags for experimental features
- Deprecate gracefully

### 4. Performance Regression

- Profile before and after
- Avoid unnecessary recomputation
- Use laziness appropriately

### 5. Not Testing Interaction

- Test Emacs mode if adding syntax
- Test JSON API if adding commands
- Test highlighting if changing syntax

## Summary

**Modification Checklist:**

- [ ] Make changes to source files
- [ ] Update all syntax levels (if applicable)
- [ ] Add type checking rules
- [ ] Add backend support (if applicable)
- [ ] Update error messages
- [ ] Write tests (success and failure)
- [ ] Update documentation
- [ ] Run test suite
- [ ] Update CHANGELOG.md
- [ ] Submit PR with clear description

**Key Files by Task:**

| Task | Files |
|------|-------|
| Syntax | `Syntax/Concrete.hs`, `Parser/Parser.y`, `Syntax/Abstract.hs` |
| Type checking | `TypeChecking/Rules/*.hs`, `TypeChecking/Monad/*.hs` |
| Builtins | `Syntax/Builtin.hs`, `TypeChecking/Primitive.hs` |
| Backend | `Compiler/*/Compiler.hs` |
| IDE | `Interaction/*.hs`, `emacs-mode/*.el` |
| Options | `Interaction/Options.hs` |
| Errors | `TypeChecking/Errors.hs` |

**Resources:**

- **HACKING.md** - Developer guide
- **ARCHITECTURE_OVERVIEW.md** - Architecture overview
- **COMPILATION_PIPELINE_TUTORIAL.md** - How code flows through system
- **TYPE_CHECKING_GUIDE.md** - Type checking details
- **BACKEND_TUTORIAL.md** - Backend system details

Happy hacking!
