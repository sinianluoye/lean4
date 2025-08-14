# Lean 4 Kernel API Reference

This document provides detailed API documentation for the Lean 4 kernel components. It serves as a reference for developers working with the kernel directly.

## Expression API (`kernel/expr.h`)

### Expression Construction

#### Basic Constructors

```cpp
// Bound variables (de Bruijn indices)
expr mk_bvar(nat const & idx);
expr mk_bvar(unsigned idx);

// Free variables  
expr mk_fvar(name const & n);

// Meta variables
expr mk_mvar(name const & n);

// Constants
expr mk_const(name const & n, levels const & ls);
expr mk_const(name const & n);  // No universe levels

// Sorts (universes)
expr mk_sort(level const & l);
expr mk_Prop();  // Proposition sort
expr mk_Type();  // Type sort

// Applications
expr mk_app(expr const & f, expr const & a);
expr mk_app(expr const & f, unsigned num_args, expr const * args);
expr mk_app(unsigned num_args, expr const * args);
expr mk_app(std::initializer_list<expr> const & l);
expr mk_app(buffer<expr> const & args);

// Lambda abstractions
expr mk_lambda(name const & n, expr const & t, expr const & e, 
               binder_info bi = mk_binder_info());

// Pi types (dependent function types)
expr mk_pi(name const & n, expr const & t, expr const & e,
           binder_info bi = mk_binder_info());

// Non-dependent function types
expr mk_arrow(expr const & t, expr const & e);

// Let expressions
expr mk_let(name const & n, expr const & t, expr const & v, expr const & b,
            bool nondep = false);

// Literals
expr mk_lit(literal const & lit);

// Metadata
expr mk_mdata(kvmap const & d, expr const & e);

// Projections
expr mk_proj(name const & s, nat const & idx, expr const & e);
expr mk_proj(name const & s, unsigned idx, expr const & e);
```

### Expression Analysis

#### Type Predicates

```cpp
// Kind testing
bool is_bvar(expr const & e);
bool is_fvar(expr const & e);
bool is_mvar(expr const & e);
bool is_const(expr const & e);
bool is_sort(expr const & e);
bool is_app(expr const & e);
bool is_lambda(expr const & e);
bool is_pi(expr const & e);
bool is_let(expr const & e);
bool is_lit(expr const & e);
bool is_mdata(expr const & e);
bool is_proj(expr const & e);
bool is_binding(expr const & e);  // lambda or pi

// Special predicates
bool is_atomic(expr const & e);
bool is_arrow(expr const & t);
bool is_shared(expr const & e);
```

#### Property Testing

```cpp
// Metavariable detection
bool has_expr_mvar(expr const & e);
bool has_univ_mvar(expr const & e);
bool has_mvar(expr const & e);

// Free variable detection
bool has_fvar(expr const & e);

// Universe parameter detection
bool has_univ_param(expr const & e);

// Bound variable analysis
bool has_loose_bvars(expr const & e);
bool has_loose_bvar(expr const & e, unsigned i);
unsigned get_loose_bvar_range(expr const & e);
```

#### Hash and Equality

```cpp
// Hashing
unsigned hash(expr const & e);
struct expr_hash { unsigned operator()(expr const & e) const; };

// Equality
bool operator==(expr const & e1, expr const & e2);
bool operator!=(expr const & e1, expr const & e2);
bool is_eqp(expr const & e1, expr const & e2);  // Pointer equality
```

### Expression Accessors

#### Bound Variables

```cpp
nat const & bvar_idx(expr const & e);
bool is_bvar(expr const & e, unsigned i);
```

#### Free Variables

```cpp
name const & fvar_name(expr const & e);
```

#### Meta Variables

```cpp
name const & mvar_name(expr const & e);
```

#### Constants

```cpp
name const & const_name(expr const & e);
levels const & const_levels(expr const & e);
bool is_const(expr const & e, name const & n);
```

#### Sorts

```cpp
level const & sort_level(expr const & e);
```

#### Applications

```cpp
expr const & app_fn(expr const & e);
expr const & app_arg(expr const & e);

// Extract application components
expr const & get_app_fn(expr const & e);
unsigned get_app_num_args(expr const & e);
expr const & get_app_args(expr const & e, buffer<expr> & args);
expr const & get_app_rev_args(expr const & e, buffer<expr> & args);
expr const & get_app_args_at_most(expr const & e, unsigned num, buffer<expr> & args);
```

#### Bindings (Lambda/Pi)

```cpp
name const & binding_name(expr const & e);
expr const & binding_domain(expr const & e);
expr const & binding_body(expr const & e);
binder_info binding_info(expr const & e);
```

#### Let Expressions

```cpp
name const & let_name(expr const & e);
expr const & let_type(expr const & e);
expr const & let_value(expr const & e);
expr const & let_body(expr const & e);
bool let_nondep(expr const & e);
```

#### Literals

```cpp
literal const & lit_value(expr const & e);
bool is_nat_lit(expr const & e);
bool is_string_lit(expr const & e);
expr lit_type(literal const & e);
```

#### Metadata

```cpp
kvmap const & mdata_data(expr const & e);
expr const & mdata_expr(expr const & e);
```

#### Projections

```cpp
name const & proj_sname(expr const & e);
nat const & proj_idx(expr const & e);
expr const & proj_expr(expr const & e);
```

### Expression Updates

```cpp
// Functional updates (create new expression with modified component)
expr update_app(expr const & e, expr const & new_fn, expr const & new_arg);
expr update_binding(expr const & e, expr const & new_domain, expr const & new_body);
expr update_binding(expr const & e, expr const & new_domain, expr const & new_body, binder_info bi);
expr update_sort(expr const & e, level const & new_level);
expr update_const(expr const & e, levels const & new_levels);
expr update_let(expr const & e, expr const & new_type, expr const & new_value, expr const & new_body);
expr update_mdata(expr const & e, expr const & new_e);
expr update_proj(expr const & e, expr const & new_e);
```

### Bound Variable Management

```cpp
// Lifting (increment de Bruijn indices)
expr lift_loose_bvars(expr const & e, unsigned s, unsigned d);
expr lift_loose_bvars(expr const & e, unsigned d);

// Lowering (decrement de Bruijn indices)
expr lower_loose_bvars(expr const & e, unsigned s, unsigned d);
expr lower_loose_bvars(expr const & e, unsigned d);
```

## Level API (`kernel/level.h`)

### Level Construction

```cpp
// Basic levels
level const & mk_level_zero();
level const & mk_level_one();

// Level arithmetic
level mk_succ(level const & l);
level mk_max(level const & l1, level const & l2);
level mk_imax(level const & l1, level const & l2);

// Parameters and metavariables
level mk_univ_param(name const & n);
level mk_univ_mvar(name const & n);
```

### Level Analysis

```cpp
// Kind testing
bool is_zero() const;
bool is_succ() const;
bool is_max() const;
bool is_imax() const;
bool is_param() const;
bool is_mvar() const;

// Hash and equality
unsigned hash() const;
bool operator==(level const & l1, level const & l2);
bool operator!=(level const & l1, level const & l2);
bool is_eqp(level const & l1, level const & l2);
```

### Level Accessors

```cpp
// Successor levels
level const & succ_of(level const & l);

// Max/IMax levels  
level const & max_lhs(level const & l);
level const & max_rhs(level const & l);
level const & imax_lhs(level const & l);
level const & imax_rhs(level const & l);

// Parameters and metavariables
name const & param_id(level const & l);
name const & mvar_id(level const & l);
name const & level_id(level const & l);  // param or mvar
```

## Type Checker API (`kernel/type_checker.h`)

### Construction

```cpp
// Constructor with environment and local context
type_checker(environment const & env, 
             local_ctx const & lctx,
             diagnostics * diag = nullptr,
             definition_safety ds = definition_safety::safe);

// Constructor with environment only
type_checker(environment const & env,
             diagnostics * diag = nullptr,
             definition_safety ds = definition_safety::safe);
```

### Core Operations

```cpp
// Type inference
expr infer(expr const & t);

// Type checking
expr check(expr const & t, names const & ps);  // With level parameters
expr check(expr const & t);                    // Without level parameters

// Definitional equality
bool is_def_eq(expr const & t, expr const & s);

// Type predicates
bool is_prop(expr const & t);
```

### Normalization

```cpp
// Weak head normal form
expr whnf(expr const & t);
expr whnf_core(expr const & e, bool cheap_rec = false, bool cheap_proj = false);

// Definition unfolding
optional<expr> unfold_definition(expr const & e);
```

### Type Enforcement

```cpp
// Ensure expression has expected type structure
expr ensure_pi(expr const & t, expr const & s);  // Must be Pi type
expr ensure_pi(expr const & t);
expr ensure_sort(expr const & t, expr const & s);  // Must be Sort
expr ensure_sort(expr const & t);

// Convenience functions
expr ensure_fun(expr const & e);   // Type of e must be Pi
expr ensure_type(expr const & e);  // Type of e must be Sort
```

### Extensions

```cpp
// Eta expansion
expr eta_expand(expr const & e);
```

## Environment API (`kernel/environment.h`)

### Construction and Basic Operations

```cpp
// Environment is typically constructed from Lean code, not directly
environment(environment const & other);
environment(environment && other);
```

### Declaration Management

```cpp
// Finding declarations
optional<constant_info> find(name const & n) const;
constant_info get(name const & n) const;

// Adding declarations
environment add(declaration const & d, bool check = true) const;

// Iteration
void for_each_constant(std::function<void(constant_info const & d)> const & f) const;
```

### Special Operations

```cpp
// Quotient types
bool is_quot_initialized() const;

// Diagnostics
diagnostics get_diag() const;
environment set_diag(diagnostics const & diag) const;
```

## Abstract API (`kernel/abstract.h`)

### Variable Abstraction

```cpp
// Abstract free variables to bound variables
expr abstract(expr const & e, unsigned n, expr const * s);
expr abstract(expr const & e, expr const & s);  // Single variable
expr abstract(expr const & e, name const & n);  // By name
```

This function converts free variables in expression `e` to bound variables, enabling the construction of lambda abstractions and Pi types.

## Replace API (`kernel/replace_fn.h`)

### Expression Transformation

```cpp
// General transformation function
expr replace(expr const & e, 
             std::function<optional<expr>(expr const &, unsigned)> const & f,
             bool use_cache = true);

// Simplified version without offset
expr replace(expr const & e,
             std::function<optional<expr>(expr const &)> const & f,
             bool use_cache = true);
```

The replace function is the primary mechanism for expression transformation:
- `f`: Transformation function called on each subexpression
- `unsigned` parameter: Current binding depth (number of enclosing binders)
- `optional<expr>` return: `none` to continue recursion, `some(expr)` to replace
- `use_cache`: Whether to cache results for performance

### Usage Patterns

The replace function enables many common operations:

```cpp
// Substitution: replace free variable with expression
expr substitute_fvar(expr const & e, name const & var, expr const & replacement) {
    return replace(e, [&](expr const & sub_e, unsigned) {
        if (is_fvar(sub_e) && fvar_name(sub_e) == var) {
            return some_expr(replacement);
        }
        return none_expr();
    });
}

// Instantiate metavariables
expr instantiate_mvars(expr const & e, std::unordered_map<name, expr> const & assignment) {
    return replace(e, [&](expr const & sub_e, unsigned) {
        if (is_mvar(sub_e)) {
            auto it = assignment.find(mvar_name(sub_e));
            if (it != assignment.end()) {
                return some_expr(it->second);
            }
        }
        return none_expr();
    });
}

// Lift de Bruijn indices
expr lift_indices(expr const & e, unsigned cutoff, unsigned amount) {
    return replace(e, [=](expr const & sub_e, unsigned depth) {
        if (is_bvar(sub_e)) {
            unsigned idx = bvar_idx(sub_e).get_small_value();
            if (idx >= cutoff + depth) {
                return some_expr(mk_bvar(idx + amount));
            }
        }
        return none_expr();
    });
}
```

## Error Handling

### Kernel Exceptions

Most kernel operations can throw `kernel_exception` for invalid operations:

```cpp
try {
    expr type = tc.check(expr);
    // Use type...
} catch (kernel_exception const & ex) {
    std::cerr << "Kernel error: " << ex.what() << std::endl;
    // Handle error...
}
```

### Common Error Conditions

- **Type mismatch**: Expression doesn't have expected type
- **Undefined constant**: Reference to non-existent declaration
- **Universe inconsistency**: Invalid universe level constraints
- **Malformed expression**: Structurally invalid expression
- **Scope violation**: Bound variable index out of range

## Performance Considerations

### Expression Sharing

- Expressions use hash-consing for memory efficiency
- Always prefer copying expressions over manual memory management
- Shared subexpressions make structural operations efficient

### Caching

- Type checker maintains internal caches for performance
- Replace function supports optional caching for repeated transformations
- Hash values and properties are cached in expressions

### Best Practices

1. **Reuse type checkers**: Creating type checkers is expensive
2. **Use appropriate sharing**: Balance memory vs. computation
3. **Cache transformation results**: For repeated operations
4. **Prefer structural over textual operations**: Work with the AST directly

This API reference provides the essential interfaces for working with the Lean 4 kernel. For implementation details and advanced usage, refer to the corresponding header files and the main kernel documentation.