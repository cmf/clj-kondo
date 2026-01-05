# Namespace Rules

This document lists the rules that should apply to all `ns` forms in Clojure, as enforced by the linters in this repository.

- **Aliased Namespace Symbols**: When a namespace has an alias, that alias should be used consistently instead of the full namespace symbol.
- **Conflicting Aliases**: An alias must uniquely refer to a single namespace. It is an error to use the same alias for two different required namespaces (e.g., `(:require [clojure.string :as str] [clojure.set :as str])`).
- **Cyclic Dependencies**: Namespaces should not have circular dependencies, where two or more namespaces depend on each other.
- **Deprecated Namespaces**: Do not use namespaces that have been marked as deprecated.
- **Discouraged Namespaces**: Do not use namespaces that have been marked as discouraged.
- **Duplicate Refer/Import Entries**: The `:refer` vector in a `:require` clause and the `:import` list should not contain duplicate entries.
- **Duplicate Requires**: Each namespace should only be required once within a given `ns` form.
- **`-main` with AOT Compilation**: A namespace containing a `-main` function intended for Ahead-Of-Time (AOT) compilation to an executable artifact must include a `(:gen-class)` directive in the `ns` form.
- **Namespace Matches Filepath**: The declared namespace in the `ns` form must correspond to its file path. For example, a file at `src/my/project.clj` should have the namespace `my.project`.
- **Namespace Naming Convention**: Namespaces should follow a consistent naming convention, typically kebab-case (e.g., `my-project.utils`).
- **Refer All**: The use of `:refer :all` and `:use` is discouraged in favor of explicit `:require` with `:as` and `:refer`.
- **Single Namespace Form**: Each file should contain exactly one `ns` form, located at the beginning of the file.
- **Unknown `ns` Clauses**: The `ns` form should only contain valid clauses (e.g., `:require`, `:import`, `:use`, `:refer-clojure`, `:gen-class`).
- **Unresolved Namespaces**: All namespaces referenced in the `ns` form (e.g., in `:require`) must be resolvable on the classpath.
- **Unsorted Requires**: All required namespaces must be sorted alphabetically to ensure consistency and readability.
- **Unused Aliases**: All defined aliases should be used.
- **Unused Imports**: All imported classes should be used.
- **Unused Namespaces**: Every required namespace should be used within the file.
- **Unused Referred Vars**: All vars that are referred from other namespaces should be used.
- **Var Shadowing**: A var defined within the namespace should not shadow a var that is referred from another namespace or implicitly from `clojure.core`.
