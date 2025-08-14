# Kernel Usage Examples

This document provides practical examples of using the Lean 4 kernel API for common tasks.

## Table of Contents

1. [Expression Construction](#expression-construction)
2. [Type Checking](#type-checking)
3. [Expression Analysis](#expression-analysis)
4. [Expression Transformation](#expression-transformation)
5. [Working with the Environment](#working-with-the-environment)
6. [Universe Level Operations](#universe-level-operations)

## Expression Construction

### Creating Basic Expressions

```cpp
#include "kernel/expr.h"
#include "kernel/level.h"

// Create universe levels
level zero_level = mk_level_zero();
level one_level = mk_succ(zero_level);

// Create basic types
expr prop = mk_Prop();                    // Prop
expr type0 = mk_Type();                   // Type
expr type1 = mk_sort(one_level);          // Type 1

// Create constants
name nat_name("Nat");
expr nat_type = mk_const(nat_name);       // Nat : Type

// Create literals
literal zero_lit(0u);
expr zero_expr = mk_lit(zero_lit);        // 0 : Nat

literal hello_lit("hello");
expr hello_expr = mk_lit(hello_lit);      // "hello" : String
```

### Building Function Types and Lambda Expressions

```cpp
// Create Pi type: Nat → Nat → Nat
name x_name("x");
name y_name("y");
expr nat_to_nat = mk_arrow(nat_type, nat_type);
expr nat_to_nat_to_nat = mk_arrow(nat_type, nat_to_nat);

// Create lambda: λ x : Nat, x
expr x_bvar = mk_bvar(0);  // de Bruijn index 0
expr identity_lambda = mk_lambda(x_name, nat_type, x_bvar);

// Create lambda: λ x y : Nat, x + y  
expr y_bvar = mk_bvar(0);  // y has index 0 (most recent)
x_bvar = mk_bvar(1);       // x has index 1 (second most recent)
expr add_const = mk_const("Nat.add");
expr add_xy = mk_app(mk_app(add_const, x_bvar), y_bvar);
expr add_lambda = mk_lambda(x_name, nat_type, 
                           mk_lambda(y_name, nat_type, add_xy));
```

### Application Expressions

```cpp
// Create function application: id 42
literal forty_two(42u);
expr forty_two_expr = mk_lit(forty_two);
expr id_applied = mk_app(identity_lambda, forty_two_expr);

// Create multi-argument application: add 1 2
literal one_lit(1u);
literal two_lit(2u);
expr one_expr = mk_lit(one_lit);
expr two_expr = mk_lit(two_lit);
expr add_app = mk_app({add_const, one_expr, two_expr});

// Alternative multi-argument construction
expr args[] = {one_expr, two_expr};
expr add_app2 = mk_app(add_const, 2, args);
```

## Type Checking

### Basic Type Checking

```cpp
#include "kernel/type_checker.h"
#include "kernel/environment.h"

// Assume we have an environment `env` with necessary declarations
environment env = /* ... */;
type_checker tc(env);

try {
    // Type check an expression
    expr type = tc.check(add_app);
    std::cout << "Type of expression: " << type << std::endl;
    
    // Just infer the type (faster, no checking)
    expr inferred_type = tc.infer(identity_lambda);
    
    // Check if two types are definitionally equal
    bool equal = tc.is_def_eq(type, nat_type);
    
    // Check if expression is a proposition
    bool is_proposition = tc.is_prop(prop);
    
} catch (kernel_exception const & ex) {
    std::cerr << "Type error: " << ex.what() << std::endl;
}
```

### Working with Dependent Types

```cpp
// Create dependent pair type: Σ n : Nat, Vector Nat n
name n_name("n");
name vector_name("Vector");
expr vector_const = mk_const(vector_name);
expr n_bvar = mk_bvar(0);
expr vector_nat_n = mk_app(mk_app(vector_const, nat_type), n_bvar);

// Create Sigma type constructor
name sigma_name("Sigma");
expr sigma_const = mk_const(sigma_name);
expr sigma_type = mk_pi(n_name, nat_type, vector_nat_n);

// Type check the dependent type
expr sigma_type_type = tc.check(sigma_type);  // Should be Type
```

## Expression Analysis

### Examining Expression Structure

```cpp
void analyze_expression(expr const & e) {
    // Basic kind checking
    if (is_app(e)) {
        expr fn = get_app_fn(e);
        unsigned num_args = get_app_num_args(e);
        std::cout << "Application with " << num_args << " arguments\n";
        
        // Extract arguments
        buffer<expr> args;
        get_app_args(e, args);
        for (unsigned i = 0; i < args.size(); ++i) {
            std::cout << "Arg " << i << ": " << args[i] << std::endl;
        }
    }
    
    if (is_lambda(e)) {
        name const & var_name = binding_name(e);
        expr const & domain = binding_domain(e);
        expr const & body = binding_body(e);
        binder_info bi = binding_info(e);
        
        std::cout << "Lambda binding " << var_name 
                  << " : " << domain << std::endl;
        
        if (is_implicit(bi)) {
            std::cout << "Binding is implicit\n";
        }
    }
    
    if (is_const(e)) {
        name const & const_name = get_const_name(e);
        levels const & const_levels = get_const_levels(e);
        std::cout << "Constant: " << const_name << std::endl;
    }
}
```

### Analyzing Expression Properties

```cpp
void analyze_properties(expr const & e) {
    // Check for various kinds of variables
    if (has_mvar(e)) {
        std::cout << "Expression contains metavariables\n";
    }
    
    if (has_fvar(e)) {
        std::cout << "Expression contains free variables\n";
    }
    
    if (has_loose_bvars(e)) {
        unsigned max_bvar = get_loose_bvar_range(e);
        std::cout << "Expression has loose bound variables up to index " 
                  << (max_bvar - 1) << std::endl;
    }
    
    // Compute hash for caching/comparison
    unsigned expr_hash = hash(e);
    std::cout << "Expression hash: " << expr_hash << std::endl;
}
```

## Expression Transformation

### Variable Substitution

```cpp
#include "kernel/replace_fn.h"

// Replace all occurrences of a free variable
expr substitute_fvar(expr const & e, name const & var, expr const & replacement) {
    return replace(e, [&](expr const & sub_e, unsigned depth) -> optional<expr> {
        if (is_fvar(sub_e) && fvar_name(sub_e) == var) {
            // Lift the replacement to account for binding depth
            return some_expr(lift_loose_bvars(replacement, depth));
        }
        return none_expr();  // Continue recursion
    });
}

// Instantiate metavariables from an assignment map
expr instantiate_mvars(expr const & e, 
                       std::unordered_map<name, expr> const & assignments) {
    return replace(e, [&](expr const & sub_e, unsigned depth) -> optional<expr> {
        if (is_mvar(sub_e)) {
            auto it = assignments.find(mvar_name(sub_e));
            if (it != assignments.end()) {
                return some_expr(lift_loose_bvars(it->second, depth));
            }
        }
        return none_expr();
    });
}
```

### Beta Reduction

```cpp
// Simple beta reduction for lambda application
optional<expr> beta_reduce(expr const & e) {
    if (is_app(e)) {
        expr const & fn = app_fn(e);
        expr const & arg = app_arg(e);
        
        if (is_lambda(fn)) {
            expr const & body = binding_body(fn);
            // Substitute bound variable 0 with the argument
            return some_expr(replace(body, [&](expr const & sub_e, unsigned depth) {
                if (is_bvar(sub_e) && bvar_idx(sub_e) == depth) {
                    return some_expr(lift_loose_bvars(arg, depth));
                }
                return none_expr();
            }));
        }
    }
    return none_expr();
}

// Apply beta reduction throughout an expression
expr normalize_beta(expr const & e) {
    return replace(e, [](expr const & sub_e, unsigned) -> optional<expr> {
        return beta_reduce(sub_e);
    });
}
```

### Abstraction

```cpp
#include "kernel/abstract.h"

// Create lambda abstraction from expression with free variable
expr create_lambda_from_fvar(expr const & body, name const & var_name, 
                            expr const & var_type) {
    // First abstract the free variable to a bound variable
    expr fvar = mk_fvar(var_name);
    expr abstracted = abstract(body, fvar);
    
    // Then create the lambda
    return mk_lambda(var_name, var_type, abstracted);
}

// Create Pi type from expression with free variable
expr create_pi_from_fvar(expr const & body, name const & var_name,
                        expr const & var_type) {
    expr fvar = mk_fvar(var_name);
    expr abstracted = abstract(body, fvar);
    return mk_pi(var_name, var_type, abstracted);
}
```

## Working with the Environment

### Querying Declarations

```cpp
void explore_environment(environment const & env) {
    // Look up a specific declaration
    name nat_add_name("Nat.add");
    optional<constant_info> add_info = env.find(nat_add_name);
    
    if (add_info) {
        std::cout << "Found Nat.add\n";
        std::cout << "Type: " << add_info->get_type() << std::endl;
        
        if (add_info->is_definition()) {
            std::cout << "Value: " << add_info->get_value() << std::endl;
        }
    }
    
    // Iterate over all declarations
    env.for_each_constant([](constant_info const & info) {
        std::cout << "Declaration: " << info.get_name() << std::endl;
        std::cout << "Type: " << info.get_type() << std::endl;
        
        if (info.is_axiom()) {
            std::cout << "  (axiom)" << std::endl;
        } else if (info.is_theorem()) {
            std::cout << "  (theorem)" << std::endl;
        } else if (info.is_definition()) {
            std::cout << "  (definition)" << std::endl;
        }
    });
}
```

### Adding Declarations

```cpp
// Add a new definition to the environment
environment add_definition_to_env(environment const & env) {
    // Create declaration components
    name def_name("my_constant");
    names level_params;  // No universe parameters
    expr def_type = nat_type;
    expr def_value = zero_expr;
    
    // Create declaration
    declaration def_decl = mk_definition(
        def_name,
        level_params,
        def_type,
        def_value,
        reducibility_hints::mk_regular(0),  // Regular definition
        definition_safety::safe             // Safe definition
    );
    
    // Add to environment (with type checking)
    return env.add(def_decl, true);
}
```

## Universe Level Operations

### Level Arithmetic

```cpp
void demonstrate_levels() {
    // Basic levels
    level zero = mk_level_zero();
    level one = mk_level_one();
    level two = mk_succ(one);
    
    // Level parameters
    name u_name("u");
    name v_name("v");
    level u_param = mk_univ_param(u_name);
    level v_param = mk_univ_param(v_name);
    
    // Level arithmetic
    level max_uv = mk_max(u_param, v_param);        // max(u, v)
    level imax_uv = mk_imax(u_param, v_param);      // imax(u, v)
    level succ_u = mk_succ(u_param);                // u + 1
    
    // Complex level expressions
    level complex = mk_max(mk_succ(u_param), v_param);  // max(u+1, v)
    
    std::cout << "Level zero: " << zero << std::endl;
    std::cout << "Level max(u,v): " << max_uv << std::endl;
    std::cout << "Level imax(u,v): " << imax_uv << std::endl;
}
```

### Level Analysis

```cpp
void analyze_level(level const & l) {
    switch (l.kind()) {
    case level_kind::Zero:
        std::cout << "Level zero\n";
        break;
    case level_kind::Succ: {
        level const & pred = succ_of(l);
        std::cout << "Successor of: " << pred << std::endl;
        break;
    }
    case level_kind::Max: {
        level const & lhs = max_lhs(l);
        level const & rhs = max_rhs(l);
        std::cout << "Max of " << lhs << " and " << rhs << std::endl;
        break;
    }
    case level_kind::IMax: {
        level const & lhs = imax_lhs(l);
        level const & rhs = imax_rhs(l);
        std::cout << "IMax of " << lhs << " and " << rhs << std::endl;
        break;
    }
    case level_kind::Param: {
        name const & param_name = param_id(l);
        std::cout << "Level parameter: " << param_name << std::endl;
        break;
    }
    case level_kind::MVar: {
        name const & mvar_name = mvar_id(l);
        std::cout << "Level metavariable: " << mvar_name << std::endl;
        break;
    }
    }
}
```

## Error Handling Best Practices

```cpp
void safe_kernel_operations(environment const & env) {
    type_checker tc(env);
    
    try {
        // Wrap potentially failing operations
        expr some_expr = /* ... */;
        expr type = tc.check(some_expr);
        
        // Use the result...
        
    } catch (kernel_exception const & ex) {
        // Handle kernel-specific errors
        std::cerr << "Kernel error: " << ex.what() << std::endl;
        
        // Possibly recover or propagate error
        
    } catch (std::exception const & ex) {
        // Handle other standard exceptions
        std::cerr << "Standard error: " << ex.what() << std::endl;
    }
}
```

## Performance Tips

### Efficient Expression Construction

```cpp
// Prefer bulk operations for multiple arguments
expr args[] = {arg1, arg2, arg3, arg4};
expr efficient_app = mk_app(function, 4, args);

// Instead of:
expr inefficient_app = mk_app(mk_app(mk_app(mk_app(function, arg1), arg2), arg3), arg4);

// Cache frequently used expressions
static expr cached_nat_type = mk_const("Nat");
static expr cached_zero = mk_lit(literal(0u));
```

### Reusing Type Checkers

```cpp
class MyProcessor {
    type_checker m_tc;
    
public:
    MyProcessor(environment const & env) : m_tc(env) {}
    
    // Reuse the same type checker for multiple operations
    void process_expressions(std::vector<expr> const & expressions) {
        for (expr const & e : expressions) {
            try {
                expr type = m_tc.check(e);
                // Process the typed expression...
            } catch (kernel_exception const & ex) {
                // Handle error...
            }
        }
    }
};
```

This example collection demonstrates the primary patterns for working with the Lean 4 kernel API. For more advanced usage and implementation details, refer to the kernel source code and the comprehensive kernel documentation.