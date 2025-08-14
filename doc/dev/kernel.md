# Lean 4 Kernel Documentation

This document provides a comprehensive overview of the Lean 4 kernel, its architecture, core data structures, and key algorithms. The kernel is the foundational layer of the Lean theorem prover that handles type checking, expression manipulation, and the core logical operations.

## Table of Contents

1. [Kernel Architecture](#kernel-architecture)
2. [Core Data Structures](#core-data-structures)
3. [Expression System](#expression-system)
4. [Universe Level System](#universe-level-system)
5. [Type Checking](#type-checking)
6. [Environment and Declarations](#environment-and-declarations)
7. [Expression Manipulation](#expression-manipulation)
8. [Key Algorithms](#key-algorithms)
9. [Usage Examples](#usage-examples)

## Kernel Architecture

The Lean 4 kernel is designed as a trusted core that implements the fundamental type theory operations. Its architecture follows these key principles:

- **Minimality**: The kernel contains only the essential components needed for type checking and logical operations
- **Correctness**: All operations are designed to preserve type safety and logical consistency
- **Performance**: Optimized data structures and algorithms for efficient theorem proving
- **Modularity**: Clear separation of concerns between different kernel components

### Main Components

The kernel consists of several interconnected modules:

- **Expression System** (`expr.h/cpp`): Core expression data structures and operations
- **Universe Levels** (`level.h/cpp`): Universe level arithmetic and management  
- **Type Checker** (`type_checker.h/cpp`): Type inference and checking algorithms
- **Environment** (`environment.h/cpp`): Global declaration storage and management
- **Local Context** (`local_ctx.h/cpp`): Local variable and hypothesis management
- **Expression Manipulation** (`abstract.h/cpp`, `replace_fn.h/cpp`): Expression transformation utilities

## Core Data Structures

### Expression (`expr`)

The `expr` class is the central data structure representing Lean expressions. It implements a functional, immutable expression tree with the following constructors:

```cpp
enum class expr_kind { 
    BVar,      // Bound variables (de Bruijn indices)
    FVar,      // Free variables  
    MVar,      // Meta variables
    Sort,      // Type sorts (Prop, Type, etc.)
    Const,     // Constants with universe levels
    App,       // Function application
    Lambda,    // Lambda abstraction
    Pi,        // Dependent function types (Pi types)
    Let,       // Let expressions
    Lit,       // Literals (natural numbers, strings)
    MData,     // Metadata annotations
    Proj       // Projection expressions
};
```

Each expression kind corresponds to a fundamental construct in dependent type theory:

- **BVar**: De Bruijn indices for bound variables, enabling capture-avoiding substitution
- **FVar**: Free variables identified by names, used in local contexts
- **MVar**: Metavariables for unification and elaboration
- **Sort**: Universe sorts forming the type hierarchy (Prop ⊂ Type₀ ⊂ Type₁ ⊂ ...)
- **Const**: Named constants with explicit universe level instantiations
- **App**: Function application with efficient representation of partial applications
- **Lambda/Pi**: Binding constructs with binder information (implicit, explicit, etc.)
- **Let**: Let-expressions with dependency tracking
- **Lit**: Primitive literals with optimized representation
- **MData**: Metadata for source positions, pretty-printing hints, etc.
- **Proj**: Structure projections for efficient field access

#### Key Features

- **Hash Consing**: Expressions are hash-consed for memory efficiency and fast equality checks
- **Shared Structure**: Subexpressions are shared to minimize memory usage
- **Cached Computations**: Hash values and flags (has_mvar, has_fvar, etc.) are precomputed and cached
- **Reference Counting**: Automatic memory management with efficient copying

### Universe Levels (`level`)

Universe levels form a hierarchy to avoid Russell's paradox:

```cpp
enum class level_kind { 
    Zero,   // Universe level 0
    Succ,   // Successor level (l + 1)
    Max,    // Maximum of two levels
    IMax,   // "Impredicative" maximum for Pi types
    Param,  // Level parameters
    MVar    // Level metavariables
};
```

The level system supports:
- **Level arithmetic**: Addition, maximum operations
- **Level parameters**: Polymorphism over universe levels
- **Impredicative maximum**: Special handling for propositions in Pi types
- **Level inference**: Automatic constraint solving for level polymorphism

### Binder Information

Function types and lambda abstractions carry binder information:

```cpp
enum class binder_info { 
    Default,         // Explicit arguments
    Implicit,        // Implicit arguments {}  
    StrictImplicit,  // Strict implicit arguments ⦃⦄
    InstImplicit     // Instance implicit arguments []
};
```

This enables Lean's sophisticated argument inference mechanism.

## Expression System

### Expression Construction

Expressions are constructed using builder functions that ensure proper invariants:

```cpp
// Basic constructors
expr mk_bvar(unsigned idx);           // Bound variable
expr mk_fvar(name const & n);         // Free variable
expr mk_const(name const & n, levels const & ls); // Constant
expr mk_app(expr const & f, expr const & a);      // Application
expr mk_lambda(name const & n, expr const & t, expr const & e); // Lambda
expr mk_pi(name const & n, expr const & t, expr const & e);     // Pi type

// Compound constructors
expr mk_app(unsigned num_args, expr const * args);  // n-ary application
expr mk_arrow(expr const & t, expr const & e);      // Non-dependent function type
```

### Expression Analysis

The kernel provides efficient analysis functions:

```cpp
// Expression inspection
bool is_app(expr const & e);
bool is_lambda(expr const & e);
bool has_mvar(expr const & e);        // Contains metavariables?
bool has_fvar(expr const & e);        // Contains free variables?
unsigned get_loose_bvar_range(expr const & e); // Maximum de Bruijn index + 1

// Application analysis
expr const & get_app_fn(expr const & e);           // Function in application
unsigned get_app_num_args(expr const & e);         // Number of arguments
expr const & get_app_args(expr const & e, buffer<expr> & args); // Extract arguments
```

### Expression Manipulation

The kernel provides sophisticated expression transformation utilities:

#### Abstract (`abstract.h`)

Converts free variables to bound variables for lambda/Pi abstraction:

```cpp
// Abstract free variables s[0]...s[n-1] to bound variables
expr abstract(expr const & e, unsigned n, expr const * s);
expr abstract(expr const & e, name const & n);  // Single variable case
```

#### Replace (`replace_fn.h`)

General expression transformation with visitor pattern:

```cpp
// Transform expressions with custom function
expr replace(expr const & e, 
             std::function<optional<expr>(expr const &, unsigned)> const & f,
             bool use_cache = true);
```

The replace function is the foundation for:
- **Substitution**: Replacing variables with expressions
- **Instantiation**: Substituting metavariables
- **Normalization**: Reducing expressions to normal form
- **Transformation**: Custom expression rewriting

## Universe Level System

### Level Arithmetic

Universe levels support arithmetic operations:

```cpp
level mk_level_zero();                    // Level 0
level mk_succ(level const & l);          // l + 1  
level mk_max(level const & l1, level const & l2);   // max(l1, l2)
level mk_imax(level const & l1, level const & l2);  // imax(l1, l2)
```

The **imax** operation is crucial for impredicativity:
- `imax(0, l) = 0` (propositions remain in Prop)
- `imax(l+1, k) = max(l+1, k)` (types follow normal maximum)

### Level Constraints

The type checker generates and solves level constraints:
- **Equality constraints**: `l₁ = l₂`
- **Ordering constraints**: `l₁ ≤ l₂`
- **Universe polymorphism**: Quantification over level parameters

## Type Checking

The `type_checker` class implements the core type checking algorithms:

### Type Inference

```cpp
class type_checker {
public:
    expr infer(expr const & t);    // Infer the type of expression t
    expr check(expr const & t);    // Type check and return type
    bool is_def_eq(expr const & t, expr const & s); // Definitional equality
    expr whnf(expr const & t);     // Weak head normal form
};
```

### Definitional Equality

The kernel implements a sophisticated definitional equality checker (`is_def_eq`) that handles:

- **Alpha equivalence**: Variable renaming
- **Beta reduction**: Application of lambda abstractions  
- **Delta reduction**: Unfolding of definitions
- **Eta expansion**: Extensionality for functions
- **Iota reduction**: Pattern matching and recursors
- **Zeta reduction**: Let-expression unfolding

### Weak Head Normal Form (WHNF)

The WHNF algorithm reduces expressions to normal form at the head position:

```cpp
expr whnf_core(expr const & e, bool cheap_rec = false, bool cheap_proj = false);
```

This includes:
- **Definition unfolding**: Replacing defined constants with their values
- **Recursor reduction**: Evaluating recursive function applications
- **Projection reduction**: Evaluating structure field access

## Environment and Declarations

### Environment (`environment`)

The environment stores all global declarations:

```cpp
class environment {
public:
    // Declaration management
    optional<constant_info> find(name const & n) const;
    constant_info get(name const & n) const;
    environment add(declaration const & d, bool check = true) const;
    
    // Iteration
    void for_each_constant(std::function<void(constant_info const & d)> const & f) const;
};
```

### Declaration Types

The kernel supports several declaration kinds:

```cpp
enum class declaration_kind { 
    Axiom,      // Axioms and postulates
    Definition, // Defined constants  
    Theorem,    // Proven theorems
    Opaque,     // Opaque definitions
    Inductive,  // Inductive types
    Mutual      // Mutually recursive definitions
};
```

Each declaration type has specific rules:
- **Axioms**: Extend the logical foundation (use with care)
- **Definitions**: Computationally relevant definitions
- **Theorems**: Proof-relevant but computationally irrelevant
- **Opaque**: Definitions with hidden computational content
- **Inductive**: Inductive type definitions with constructors and recursors

### Declaration Safety

Declarations can be marked with safety levels:

```cpp
enum class definition_safety { 
    unsafe,   // Potentially unsound (axioms, extern functions)
    safe,     // Proven safe
    partial   // Potentially non-terminating
};
```

## Expression Manipulation

### Bound Variable Management

The kernel provides utilities for managing de Bruijn indices:

```cpp
// Bound variable operations
bool has_loose_bvars(expr const & e);
bool has_loose_bvar(expr const & e, unsigned i);
expr lift_loose_bvars(expr const & e, unsigned s, unsigned d);   // Lift indices
expr lower_loose_bvars(expr const & e, unsigned s, unsigned d);  // Lower indices
```

### Local Context (`local_ctx`)

Local contexts manage free variables and local hypotheses:

```cpp
class local_ctx {
public:
    // Variable management  
    expr mk_local_decl(name const & n, expr const & type);
    optional<local_decl> find_local_decl(name const & n) const;
    
    // Context operations
    bool is_well_formed(expr const & e) const;
    expr instantiate_mvars(expr const & e) const;
};
```

### Metavariable Management

Metavariables enable elaboration and unification:

- **Assignment**: Metavariables can be assigned expressions
- **Scoping**: Metavariables respect local context boundaries  
- **Occurs check**: Prevention of infinite solutions
- **Unification**: Finding substitutions to make expressions equal

## Key Algorithms

### Unification

The kernel implements higher-order unification for:
- **Pattern unification**: Solvable subset of higher-order unification
- **Constraint postponement**: Delaying difficult constraints
- **Approximation**: Conservative approximations for undecidable cases

### Reduction

Multiple reduction strategies are supported:
- **Call-by-name**: Lazy evaluation strategy
- **Call-by-value**: Eager evaluation for proofs
- **Weak head normal form**: Minimal reduction for type checking
- **Full normalization**: Complete reduction for decidable equality

### Conversion Checking

The conversion checker determines when two types are definitionally equal:
1. **Syntactic equality**: Fast pointer comparison
2. **Alpha equivalence**: Variable renaming
3. **Head reduction**: Reduce both expressions to WHNF
4. **Structural comparison**: Compare constructors recursively
5. **Eta expansion**: Handle extensionality
6. **Delta reduction**: Unfold definitions as needed

## Usage Examples

### Basic Expression Construction

```cpp
// Create lambda expression: λ x : Nat, x + 1
name x_name("x");
expr nat_type = mk_const("Nat");
expr x_var = mk_bvar(0);
expr one = mk_const("Nat.one");
expr add = mk_const("Nat.add");
expr body = mk_app(mk_app(add, x_var), one);
expr lambda_expr = mk_lambda(x_name, nat_type, body);
```

### Type Checking

```cpp
// Check if expression is well-typed
type_checker tc(env);
try {
    expr type = tc.check(expr);
    std::cout << "Expression has type: " << type << std::endl;
} catch (kernel_exception & ex) {
    std::cout << "Type error: " << ex.what() << std::endl;
}
```

### Expression Transformation

```cpp
// Replace all occurrences of a free variable
expr substitute_var(expr const & e, name const & var, expr const & replacement) {
    return replace(e, [&](expr const & sub_e, unsigned) -> optional<expr> {
        if (is_fvar(sub_e) && fvar_name(sub_e) == var) {
            return some_expr(replacement);
        }
        return none_expr();
    });
}
```

### Environment Operations

```cpp
// Add a new definition to the environment
declaration def_decl = mk_definition("my_function", level_params, type, value, 
                                   reducibility_hints::mk_regular(0),
                                   definition_safety::safe);
environment new_env = env.add(def_decl);
```

This documentation provides a comprehensive overview of the Lean 4 kernel architecture and its key components. The kernel serves as the trusted foundation for all higher-level Lean operations, ensuring type safety and logical consistency throughout the system.