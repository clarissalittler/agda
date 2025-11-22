# Type Checking in Agda: A Deep Dive

This guide explains how Agda's type checker works, focusing on the TCM monad and the type checking process for dependent types.

## Table of Contents

1. [Introduction to Type Checking](#introduction-to-type-checking)
2. [The TCM Monad](#the-tcm-monad)
3. [TCM State and Environment](#tcm-state-and-environment)
4. [Type Checking Rules](#type-checking-rules)
5. [Meta-Variables and Constraint Solving](#meta-variables-and-constraint-solving)
6. [Conversion Checking](#conversion-checking)
7. [Pattern Matching and Coverage](#pattern-matching-and-coverage)
8. [Termination Checking](#termination-checking)
9. [Practical Examples](#practical-examples)
10. [Debugging Type Checking](#debugging-type-checking)

## Introduction to Type Checking

### What is Dependent Type Checking?

In a **dependently-typed language**, types can depend on values:

```agda
-- Type depends on the value n
Vec : Set → Nat → Set

-- Function type depends on value n
head : {A : Set} {n : Nat} → Vec A (suc n) → A
```

This means:
- Types must be **evaluated** during type checking
- Type checking and **normalization** are intertwined
- We need to solve **equations between types** (unification)
- **Meta-variables** represent unknowns to be solved

### Agda's Approach

Agda implements **bidirectional type checking**:

1. **Checking mode**: Check that term has expected type
   ```agda
   check : Term -> Type -> TCM ()
   ```

2. **Inference mode**: Infer the type of a term
   ```agda
   infer : Term -> TCM Type
   ```

The type checker switches between modes as needed.

**Code Location:** `src/full/Agda/TypeChecking/Rules/Term.hs`

## The TCM Monad

### Definition

ALL type checking happens in the **TCM (Type Checking Monad)**:

```haskell
-- Location: src/full/Agda/TypeChecking/Monad/Base.hs:6163

newtype TCMT m a = TCM { unTCM :: Strict.IORef TCState -> TCEnv -> m a }

type TCM = TCMT IO
```

This is a **reader-state-exception-IO monad** that provides:

### Components

1. **IORef TCState** (Mutable State)
   - The signature (all definitions)
   - Open meta-variables
   - Constraints
   - Module information
   - Statistics

2. **TCEnv** (Read-Only Environment)
   - Current context (local variables)
   - Command-line options
   - Current module
   - Highlighting info
   - Include directories

3. **IO** (Effect Layer)
   - File operations
   - Error reporting
   - Debugging output
   - Performance tracking

4. **Exceptions**
   - Type errors
   - Pattern match errors
   - Internal errors

### Why This Design?

The TCM monad encapsulates all the **global and local information** needed for type checking:

- **Global state** (TCState): Shared across all modules
- **Local context** (TCEnv): Changes as we descend into terms
- **IO**: Needed for reading files, reporting errors
- **Efficiency**: IORef allows mutation for performance

### Basic Operations

```haskell
-- Read from environment
ask :: TCM TCEnv
asks :: (TCEnv -> a) -> TCM a

-- Modify state
get :: TCM TCState
put :: TCState -> TCM ()
modify :: (TCState -> TCState) -> TCM ()

-- Error handling
throwError :: TypeError -> TCM a
catchError :: TCM a -> (TCError -> TCM a) -> TCM a

-- IO operations
liftIO :: IO a -> TCM a
```

**Code Location:** `src/full/Agda/TypeChecking/Monad/Base.hs`

## TCM State and Environment

### TCState: Global Mutable State

The **TCState** contains (simplified):

```haskell
data TCState = TCState
  { stSignature :: Signature
      -- ^ All type-checked definitions
  , stMetaStore :: MetaStore
      -- ^ Open meta-variables
  , stConstraints :: Constraints
      -- ^ Unsolved constraints
  , stModuleToSource :: ModuleToSource
      -- ^ Module name → file mapping
  , stLoadedFileCache :: LoadedFileCache
      -- ^ Cached interface files
  , stStatistics :: Statistics
      -- ^ Performance statistics
  , ...
  }
```

#### Key Components

**1. Signature**

Contains all defined constants:

```haskell
type Signature = Map QName Definition

data Definition = Definition
  { defArgInfo :: ArgInfo
  , defName :: QName
  , defType :: Type
  , defPolarity :: [Polarity]
  , defOccurrence :: Occurrence
  , defDisplay :: [DisplayForm]
  , theDef :: Defn
  }

data Defn
  = Axiom
  | Function { funClauses :: [Clause], funCompiled :: CompiledClauses, ... }
  | Datatype { dataCons :: [QName], dataPars :: Nat, ... }
  | Record { recFields :: [Dom QName], ... }
  | Constructor { conData :: QName, ... }
  | Primitive { primClauses :: [Clause], ... }
  | ...
```

**Access:** Use lenses like `stSignature`, `sigDefinitions`

**2. MetaStore**

Tracks unsolved meta-variables:

```haskell
type MetaStore = HashMap MetaId MetaVariable

data MetaVariable = MetaVar
  { mvInfo :: MetaInfo
  , mvPriority :: MetaPriority
  , mvFrozen :: Frozen
  , mvInstantiation :: MetaInstantiation
  , ...
  }

data MetaInstantiation
  = Instantiated Term  -- Solved!
  | Open               -- Still unknown
  | Blocked Blocker    -- Blocked on something
```

**3. Constraints**

Equations to solve:

```haskell
type Constraints = [Constraint]

data Constraint
  = ValueCmp Comparison Type Term Term
      -- ^ t1 == t2 or t1 <= t2
  | ElimCmp [Polarity] Type Term [Elim] [Elim]
      -- ^ Comparing eliminations
  | SortCmp Comparison Sort Sort
      -- ^ Sort comparison
  | LevelCmp Comparison Level Level
      -- ^ Universe level comparison
  | UnBlock MetaId
      -- ^ Wait for meta to be solved
  | FindInstance MetaId
      -- ^ Solve via instance search
  | ...
```

### TCEnv: Read-Only Environment

The **TCEnv** contains local context and options:

```haskell
data TCEnv = TCEnv
  { envContext :: Context
      -- ^ Local variables (de Bruijn)
  , envModuleName :: ModuleName
      -- ^ Current module
  , envOptions :: CommandLineOptions
      -- ^ Command-line flags
  , envMutualBlock :: Maybe MutualId
      -- ^ Currently checking mutual block
  , envTerminationCheck :: TerminationCheck
      -- ^ Is termination checking enabled?
  , envRange :: Range
      -- ^ Source location for errors
  , envHighlightingRange :: Range
      -- ^ Range to highlight
  , envCall :: Maybe (Closure Call)
      -- ^ Current call (for error traces)
  , ...
  }
```

#### Key Component: Context

The **context** is a stack of local variables:

```haskell
type Context = [ContextEntry]

data ContextEntry = CtxVar
  { ceName :: Name
  , ceType :: Dom Type
  }
```

As we check terms, we extend the context:

```agda
-- Checking: λ x → body
-- Before: Context = []
-- After:  Context = [CtxVar "x" (Dom Nat)]
```

Variables are accessed via **de Bruijn indices**:
- Index 0: Most recent binding
- Index 1: Next outer binding
- etc.

### Working with TCM

**Example: Looking up a definition**

```haskell
getConstInfo :: QName -> TCM Definition
getConstInfo qname = do
  sig <- use stSignature
  case lookupDefinition qname sig of
    Just def -> return def
    Nothing  -> typeError $ NotInScope qname
```

**Example: Extending context**

```haskell
addContext :: Name -> Dom Type -> TCM a -> TCM a
addContext x ty m = local (\ env -> env { envContext = CtxVar x ty : envContext env }) m
```

**Example: Creating a meta-variable**

```haskell
newMeta :: Type -> TCM Term
newMeta ty = do
  mid <- fresh
  let mv = MetaVar { mvInstantiation = Open, ... }
  modifyMetaStore (insertMetaVar mid mv)
  return (MetaV mid [])
```

**Code Locations:**
- State: `src/full/Agda/TypeChecking/Monad/State.hs`
- Environment: `src/full/Agda/TypeChecking/Monad/Env.hs`
- Context: `src/full/Agda/TypeChecking/Monad/Context.hs`
- Signature: `src/full/Agda/TypeChecking/Monad/Signature.hs`
- Meta-variables: `src/full/Agda/TypeChecking/Monad/MetaVars.hs`

## Type Checking Rules

### Entry Points

Type checking starts at **declarations**:

```haskell
-- Location: src/full/Agda/TypeChecking/Rules/Decl.hs

checkDecl :: A.Declaration -> TCM ()
```

This dispatches to specialized checkers:

```haskell
checkDecl (A.TypeSig info x ty) = checkTypeSignature info x ty
checkDecl (A.FunClause lhs rhs) = checkFunClause lhs rhs
checkDecl (A.DataDef x pars cons) = checkDataDef x pars cons
checkDecl (A.RecDef x fields) = checkRecDef x fields
...
```

### Checking Terms

The main term checker:

```haskell
-- Location: src/full/Agda/TypeChecking/Rules/Term.hs

checkExpr :: A.Expr -> Type -> TCM Term
```

**Example: Checking a variable**

```haskell
checkExpr (A.Var x) expectedType = do
  actualType <- typeOfVar x
  compareTerm actualType expectedType
  return (Var x [])
```

**Example: Checking an application**

```haskell
checkExpr (A.App f arg) expectedType = do
  -- Infer type of function
  funType <- inferExpr f
  -- Check it's a function type
  (argType, resultType) <- isPiType funType
  -- Check the argument
  checkedArg <- checkExpr arg argType
  -- Check result type matches expected
  compareTerm resultType expectedType
  return (Def f [Apply checkedArg])
```

**Example: Checking a lambda**

```haskell
checkExpr (A.Lam x body) expectedType = do
  -- Expected type must be a Pi type
  (argType, resultType) <- isPiType expectedType
  -- Extend context with argument
  addContext x argType $ do
    -- Check body with result type
    checkedBody <- checkExpr body resultType
    return (Lam argType (Abs x checkedBody))
```

### Inference vs Checking

Some terms are **checked**, others **inferred**:

**Checked** (have expected type):
- Lambda abstractions
- Let expressions
- Pattern matching

**Inferred** (type computed):
- Variables
- Defined constants
- Applications
- Literals

**Switching modes:**

```haskell
-- Check by first inferring, then comparing
checkExpr expr expectedType = do
  (term, inferredType) <- inferExpr expr
  compareTerm inferredType expectedType
  return term

-- Infer by checking against meta
inferExpr expr = do
  metaType <- newTypeMeta
  term <- checkExpr expr metaType
  actualType <- instantiate metaType
  return (term, actualType)
```

### Type Checking Data Types

**Example: Checking a data type**

```agda
data Nat : Set where
  zero : Nat
  suc  : Nat → Nat
```

**Process:**

1. **Check data signature**
   ```haskell
   checkDataDef "Nat" [] Set $ do
     -- Nat : Set is well-formed
     checkType Set
   ```

2. **Check constructors**
   ```haskell
   -- zero : Nat
   checkConstructor "zero" Nat

   -- suc : Nat → Nat
   checkConstructor "suc" (Pi (Dom Nat) (Abs Nat))
   ```

3. **Add to signature**
   ```haskell
   addConstant "Nat" $ Datatype
     { dataCons = ["zero", "suc"]
     , dataPars = 0
     , ...
     }
   ```

### Type Checking Functions

**Example: Checking a function**

```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)
```

**Process:**

1. **Check type signature**
   ```haskell
   checkTypeSignature "_+_" (Pi Nat (Pi Nat Nat))
   ```

2. **Check each clause**
   ```haskell
   -- Clause 1: zero + n = n
   checkClause [ConP zero, VarP "n"] (Var "n") $ do
     -- Add patterns to context
     addContext "n" Nat $ do
       -- Check RHS
       checkExpr (Var "n") Nat  -- OK

   -- Clause 2: suc m + n = suc (m + n)
   checkClause [ConP suc [VarP "m"], VarP "n"] (App suc (App _+_ [m, n])) $ do
     addContext "m" Nat $ addContext "n" Nat $ do
       checkExpr (App suc (App _+_ [m, n])) Nat  -- OK
   ```

3. **Check coverage**
   ```haskell
   checkCoverage "_+_" [[zero, n], [suc m, n]]
   -- Covers all constructors of Nat in first position ✓
   ```

4. **Check termination**
   ```haskell
   checkTermination "_+_"
   -- Recursive call: m + n where pattern is suc m
   -- m is structurally smaller ✓
   ```

5. **Compile patterns to case tree**
   ```haskell
   compileClauses [[zero, n], [suc m, n]]
   -- Result: Case tree for efficient evaluation
   ```

**Code Locations:**
- Declarations: `src/full/Agda/TypeChecking/Rules/Decl.hs`
- Terms: `src/full/Agda/TypeChecking/Rules/Term.hs`
- Data types: `src/full/Agda/TypeChecking/Rules/Data.hs`
- Functions: `src/full/Agda/TypeChecking/Rules/Def.hs`
- Records: `src/full/Agda/TypeChecking/Rules/Record.hs`

## Meta-Variables and Constraint Solving

### What are Meta-Variables?

**Meta-variables** represent **unknown terms or types** to be solved:

```agda
id : {A : Set} → A → A
id x = x

-- When checking: id 5
-- 1. Create meta ?0 for implicit A
-- 2. Check 5 : ?0
-- 3. Solve ?0 = Nat
```

Meta-variables are written `?n` in Agda's output.

### Creating Meta-Variables

```haskell
-- Location: src/full/Agda/TypeChecking/MetaVars.hs

newMeta :: Type -> TCM Term
newMeta ty = do
  mid <- fresh  -- Generate fresh MetaId
  ctx <- getContext
  let mv = MetaVar
        { mvInfo = MetaInfo { miMetaType = ty, miModality = ... }
        , mvPriority = NormalPriority
        , mvInstantiation = Open
        , mvListeners = []
        }
  insertMetaVar mid mv
  return (MetaV mid $ map Apply $ reverse $ zipWith (\i _ -> var i) [0..] ctx)
```

### Constraint Generation

When the type checker encounters an equality that can't be immediately verified, it generates a **constraint**:

```haskell
-- Location: src/full/Agda/TypeChecking/Conversion.hs

compareTerm :: Type -> Term -> Term -> TCM ()
compareTerm ty t1 t2 = do
  t1' <- reduce t1
  t2' <- reduce t2
  case (t1', t2') of
    -- Same constructor → OK
    (Con c1 args1, Con c2 args2) | c1 == c2 ->
      compareElims (conType c1) args1 args2

    -- Meta-variable → create constraint
    (MetaV mid _, _) ->
      addConstraint (ValueCmp CmpEq ty t1' t2')

    -- Stuck → create constraint
    _ | isStuck t1' || isStuck t2' ->
      addConstraint (ValueCmp CmpEq ty t1' t2')

    -- Different → type error
    _ -> typeError $ UnequalTerms CmpEq t1' t2' ty
```

### Constraint Solving

Constraints are solved via **unification**:

```haskell
-- Location: src/full/Agda/TypeChecking/MetaVars/Solve.hs

solveConstraints :: TCM ()
solveConstraints = do
  cs <- getConstraints
  forM_ cs $ \c -> solveConstraint c
  -- Repeat until fixed point

solveConstraint :: Constraint -> TCM ()
solveConstraint (ValueCmp CmpEq ty (MetaV mid elims) rhs) = do
  -- Try to solve: ?mid elims = rhs
  -- Invert elims to get solution for ?mid
  solution <- invert elims rhs
  assignMeta mid solution

solveConstraint (FindInstance mid) = do
  -- Search for instance
  candidates <- findCandidates mid
  -- Try each candidate
  ...
```

### Pattern Unification

Agda uses **pattern unification** - a fragment of higher-order unification:

**Solvable patterns:**
```
?0 x y = f x y     → ?0 := λ x y → f x y  ✓
?0 5   = f 5       → ?0 := f              ✓
```

**Unsolvable patterns:**
```
?0 x x = f x       → Can't solve (duplicate variable)  ✗
?0 (f x) = g x     → Can't solve (non-variable arg)    ✗
```

### Example: Implicit Argument Resolution

```agda
id : {A : Set} → A → A
id x = x

test : Nat
test = id 5
```

**Type checking steps:**

1. **Infer type of `id`:**
   ```
   id : {A : Set} → A → A
   ```

2. **Create meta for implicit `{A}`:**
   ```
   id {?0} : ?0 → ?0
   ```

3. **Check argument `5`:**
   ```
   5 : ?0
   ```

4. **Generate constraint:**
   ```
   ?0 = Nat  (because 5 : Nat)
   ```

5. **Solve constraint:**
   ```
   ?0 := Nat
   ```

6. **Final term:**
   ```
   id {Nat} 5 : Nat
   ```

### Debugging Meta-Variables

```bash
# Show unsolved metas
agda --verbose=tc.meta:100 File.agda

# Show constraint solving
agda --verbose=tc.constr:100 File.agda
```

**Code Locations:**
- Meta-variable creation: `src/full/Agda/TypeChecking/MetaVars.hs`
- Constraint solving: `src/full/Agda/TypeChecking/MetaVars/Solve.hs`
- Pattern unification: `src/full/Agda/TypeChecking/MetaVars/Unify.hs`

## Conversion Checking

### What is Conversion?

In dependent types, we need to check **type equality**:

```agda
f : (n : Nat) → Vec Nat (n + 0)
g : (n : Nat) → Vec Nat n

-- Are these types equal?
Vec Nat (n + 0) == Vec Nat n  ???

-- Need to evaluate: n + 0 ~> n
```

**Conversion checking** determines if two terms are equal **up to computation**.

### Reduction

**Entry point:** `src/full/Agda/TypeChecking/Reduce.hs`

```haskell
reduce :: Term -> TCM Term
```

Reduces a term to **weak head normal form (WHNF)**:

```haskell
reduce (Def f args) = do
  def <- getConstInfo f
  case theDef def of
    Function { funCompiled = Just cc } ->
      -- Use compiled clauses for reduction
      reduceWithCompiledClauses cc args
    _ -> return (Def f args)  -- Already in WHNF

reduce (App f arg) = do
  f' <- reduce f
  case f' of
    Lam _ body -> reduce (subst arg body)  -- β-reduction
    _ -> return (App f' arg)

reduce (MetaV mid args) = do
  inst <- lookupMeta mid
  case inst of
    Instantiated term -> reduce (apply term args)
    _ -> return (MetaV mid args)  -- Stuck

reduce term = return term  -- Already in WHNF
```

**Example:**

```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)

-- Reduce: (suc (suc zero)) + (suc zero)
-- Step 1: Pattern match on first arg
--         → suc ((suc zero) + (suc zero))
-- Step 2: Pattern match again
--         → suc (suc (zero + (suc zero)))
-- Step 3: Pattern match again
--         → suc (suc (suc zero))
-- WHNF!
```

### Conversion Algorithm

```haskell
-- Location: src/full/Agda/TypeChecking/Conversion.hs

compareAs :: Comparison -> Type -> Term -> Term -> TCM ()
compareAs cmp ty t1 t2 = do
  -- Reduce both terms
  t1' <- reduce t1
  t2' <- reduce t2

  -- Compare
  case (t1', t2') of
    -- Syntactically equal
    _ | t1' == t2' -> return ()

    -- Both constructors
    (Con c1 args1, Con c2 args2)
      | c1 == c2 -> compareElims (conType c1) args1 args2
      | otherwise -> typeError $ UnequalTerms cmp t1' t2' ty

    -- Both functions → η-equality
    (Lam info1 body1, Lam info2 body2) ->
      compareAs cmp (absBody ty) body1 body2

    -- Eta-expand non-lambda against lambda
    (Lam info body, _) -> do
      v <- newVar (absBody ty)
      compareAs cmp (absBody ty) (absApp body v) (raise 1 t2' `apply` [v])

    -- Meta-variable → create constraint
    (MetaV mid _, _) ->
      addConstraint (ValueCmp cmp ty t1' t2')

    -- Blocked → create constraint
    _ | isBlocked t1' || isBlocked t2' ->
      addConstraint (ValueCmp cmp ty t1' t2')

    -- Otherwise → not equal
    _ -> typeError $ UnequalTerms cmp t1' t2' ty
```

### Eta-Equality

Agda supports **η-equality** for functions and records:

**Functions:**
```
f == λ x → f x  (for any f : A → B)
```

**Records:**
```
r == record { field1 = r.field1; field2 = r.field2; ... }
```

This is handled during conversion checking.

### Normalization

Sometimes we need **full normalization** (not just WHNF):

```haskell
normalise :: Term -> TCM Term
normalise term = do
  term' <- reduce term
  case term' of
    Def f args -> Def f <$> normaliseElims args
    Con c args -> Con c <$> normaliseElims args
    Lam info body -> Lam info <$> normalise body
    Pi dom cod -> Pi <$> normalise dom <*> normalise cod
    _ -> return term'
```

**Use cases:**
- Printing terms to users
- Checking definitional equality thoroughly
- Evaluating at compile-time

**Code Location:** `src/full/Agda/TypeChecking/Reduce.hs`

## Pattern Matching and Coverage

### Pattern Compilation

**Entry:** `src/full/Agda/TypeChecking/Coverage.hs`

Pattern matching clauses are compiled to **case trees**:

```agda
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)
```

**Compiled clause:**

```haskell
Case 0  -- Match on argument 0
  { conBranches =
      [ (zero, Done ["n"] (Var 0))  -- zero + n = n
      , (suc,  Done ["m", "n"]      -- suc m + n = ...
          (Con suc [Def _+_ [Var 1, Var 0]]))
      ]
  , litBranches = []
  , catchAllBranch = Nothing
  }
```

### Coverage Checking

**Checks:**
1. **Exhaustiveness**: All cases covered
2. **Non-overlapping**: No redundant patterns

**Example:**

```agda
f : Bool → Nat
f true = 0
-- Missing case: f false = ???
-- ERROR: Incomplete pattern matching
```

**Algorithm:**

1. Build **split tree** from patterns
2. Check all constructor cases are covered
3. Check no patterns are unreachable

**Code Location:** `src/full/Agda/TypeChecking/Coverage.hs`

### Split Tree

The split tree records how patterns were split:

```haskell
data SplitTree
  = SplittingDone  -- No more splits
  | SplitAt Arg Int LazySplitTree [SplitTree]
      -- Split argument N on constructors
```

## Termination Checking

### Why Termination Matters

In dependent types, **types can compute**:

```agda
loop : Nat
loop = loop

T : Nat → Set
T n = ...

-- If we allow loop in types, type checking doesn't terminate!
```

Agda ensures **all recursive functions terminate**.

### Termination Checking Algorithm

**Entry:** `src/full/Agda/Termination/TermCheck.hs`

**Approach: Structural recursion**

A function terminates if recursive calls are on **structurally smaller** arguments:

```agda
-- OK: m is structurally smaller than suc m
_+_ : Nat → Nat → Nat
zero  + n = n
suc m + n = suc (m + n)  -- ✓ m < suc m

-- NOT OK: n is not smaller
bad : Nat → Nat
bad n = bad n  -- ✗ n = n (not smaller)
```

**Algorithm:**

1. **Build call graph**: Track all recursive calls
2. **Annotate with size changes**: Which arguments decrease?
3. **Check for decreasing path**: Is there always a decreasing argument?

### Sized Types

For more complex termination proofs, use **sized types**:

```agda
{-# OPTIONS --sized-types #-}

data Nat : {i : Size} → Set where
  zero : {i : Size} → Nat {↑ i}
  suc  : {i : Size} → Nat {i} → Nat {↑ i}

-- i bounds the size
countdown : {i : Size} → Nat {i} → Nat
countdown zero = zero
countdown (suc n) = countdown n  -- n : Nat {i}, smaller than Nat {↑ i}
```

**Code Location:** `src/full/Agda/Termination/`, `src/full/Agda/TypeChecking/SizedTypes/`

## Practical Examples

### Example 1: Checking a Simple Function

```agda
double : Nat → Nat
double n = n + n
```

**Type checking trace:**

```haskell
1. checkTypeSignature "double" (Pi Nat Nat)
   → Add to signature

2. checkFunClause [VarP "n"] (App _+_ [Var "n", Var "n"])
   → Add "n" to context: Context = [CtxVar "n" Nat]
   → Check RHS: n + n
     → Infer: n : Nat
     → Infer: _+_ : Nat → Nat → Nat
     → Check: n : Nat ✓
     → Check: n : Nat ✓
     → Result type: Nat
   → Compare Nat with expected Nat ✓

3. checkCoverage "double" [[VarP "n"]]
   → All cases covered ✓

4. checkTermination "double"
   → Non-recursive ✓
```

### Example 2: Dependent Function

```agda
vec-head : {A : Set} {n : Nat} → Vec A (suc n) → A
vec-head (x :: xs) = x
```

**Type checking trace:**

```haskell
1. checkTypeSignature
   → {A : Set} {n : Nat} → Vec A (suc n) → A
   → Implicit arguments noted

2. checkFunClause
   → Pattern: x :: xs
   → Context before: []
   → Create metas: ?A : Set, ?n : Nat
   → Match pattern (x :: xs) against Vec ?A (suc ?n)
     → Constructor :: : {A : Set} {n : Nat} → A → Vec A n → Vec A (suc n)
     → Unify: ?A with ?A ✓
     → Unify: suc ?n with suc ?n ✓
     → Bind: x : ?A, xs : Vec ?A ?n
   → Context: [CtxVar "xs" (Vec ?A ?n), CtxVar "x" ?A]
   → Check RHS: x
     → Type of x: ?A
     → Expected: ?A
     → ✓

3. Solve remaining metas
   → ?A and ?n remain polymorphic (good!)
```

### Example 3: Instance Arguments

```agda
_==_ : {A : Set} {{Eq A}} → A → A → Bool

test : Bool
test = 5 == 5
```

**Type checking:**

```haskell
1. Check: 5 == 5
   → Infer type of _==_: {A : Set} {{Eq A}} → A → A → Bool
   → Create meta for A: ?0
   → Create constraint for instance: FindInstance ?1 (Eq ?0)
   → Check: 5 : ?0 → solve ?0 = Nat
   → Check: 5 : Nat ✓
   → Solve instance constraint:
     → Search for: Eq Nat
     → Find: eqNat : Eq Nat
     → Solve: ?1 := eqNat
   → Result: _==_ {Nat} {{eqNat}} 5 5 : Bool
```

## Debugging Type Checking

### Verbose Output

```bash
# General type checking
agda --verbose=tc:10 File.agda

# Specific components
agda --verbose=tc.term.args:100     # Argument checking
agda --verbose=tc.conv:100          # Conversion
agda --verbose=tc.meta:100          # Meta-variables
agda --verbose=tc.constr:100        # Constraint solving
agda --verbose=tc.cover:100         # Coverage checking
agda --verbose=term:100             # Termination checking
```

### Common Errors

**1. Unsolved metas**
```
Unsolved metas at the following locations:
  File.agda:10,5-10
```
→ Type checker couldn't infer implicit argument

**Fix:** Provide explicit argument or more constraints

**2. Type mismatch**
```
Nat != Bool
when checking that the expression ...
```
→ Term has wrong type

**3. Coverage error**
```
Incomplete pattern matching for f. Missing cases:
  f false
```
→ Not all cases handled

**4. Termination error**
```
Termination checking failed for the following functions:
  f
```
→ Can't prove function terminates

**Fix:** Add `{-# TERMINATING #-}` pragma or use sized types

### Interactive Debugging

In Emacs:

```
C-c C-l    Load file
C-c C-d    Deduce type (infer)
C-c C-n    Normalize expression
C-c C-,    Show goal and context
C-c C-.    Show goal, context, and inferred type
```

## Summary

**Key Takeaways:**

1. **TCM Monad** encapsulates all type checking state and context
2. **Bidirectional checking** switches between checking and inference
3. **Meta-variables** represent unknowns, solved via pattern unification
4. **Conversion** checks equality up to computation via reduction
5. **Pattern compilation** creates efficient case trees
6. **Termination checking** ensures type checking terminates

**Code Tour:**

```
TypeChecking/
├── Monad/
│   ├── Base.hs          # TCM monad definition
│   ├── State.hs         # Global state operations
│   ├── Context.hs       # Local context operations
│   ├── MetaVars.hs      # Meta-variable operations
│   └── Signature.hs     # Signature operations
├── Rules/
│   ├── Term.hs          # Term type checking
│   ├── Decl.hs          # Declaration type checking
│   ├── Data.hs          # Data type checking
│   └── Def.hs           # Function definition checking
├── Conversion.hs        # Type equality checking
├── Reduce.hs            # Term reduction
├── MetaVars/
│   ├── Solve.hs         # Constraint solving
│   └── Unify.hs         # Unification
└── Coverage.hs          # Pattern coverage checking
```

## Next Steps

- Read **BACKEND_TUTORIAL.md** to understand code generation
- Read **MODIFICATION_GUIDE.md** to learn how to extend the type checker
- Explore `src/full/Agda/TypeChecking/` for full implementation

Happy type checking!
