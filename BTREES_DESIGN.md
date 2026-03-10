# BTrees: Design and Implementation

## Introduction

BTrees are scalable persistent components built around a modified BTree (specifically, B+-Tree) data structure. They are highly optimized for use inside the Zope Object Database (ZODB), particularly within its "optimistic concurrency" paradigm, including explicit resolution of conflicts detected by that mechanism.

Unlike standard Python dictionaries which require the entire collection to be loaded into memory, BTrees distribute their keys across numerous tree nodes. Because these nodes are stored in sorted order, they can be unpickled and brought into memory individually as they are accessed. This allows BTrees to efficiently handle massive datasets (e.g., hundreds of thousands of entries) without significant memory overhead.

## Key Concepts

### Data Structure Variants

The `BTrees` package provides a large collection of specialized data structures to maximize performance and memory efficiency depending on the data types being stored. The core structures are grouped by the types of their keys and values, denoted by a two-letter prefix (e.g., `OO`, `II`, `IO`):

*   **O (Object):** Any sortable Python object.
*   **I (Integer):** 32-bit signed integer.
*   **L (Long integer):** 64-bit signed integer.
*   **F (Float):** 32-bit C-language `float`.
*   **U (Unsigned):** 32-bit unsigned integer.
*   **Q (Quad):** 64-bit unsigned integer.

For example, `IOBTree` is a mapping with 32-bit integer keys and arbitrary Python objects as values. `OOBTree` maps objects to objects.

### Core Types

Each variant module (e.g., `BTrees.OOBTree`) defines four fundamental types:

1.  **BTree:** A multi-level tree mapping supporting usual dictionary methods (e.g., `update`, `keys`). Used for large datasets.
2.  **Bucket:** A single-level mapping that acts as the leaf node for a BTree. Allocated contiguously, like a Python list. Pickled/unpickled in its entirety. Used when the dataset is known to be small.
3.  **TreeSet:** A multi-level tree set containing only keys (no values), similar to Python's `set`. Used for large datasets.
4.  **Set:** A single-level set that acts as the leaf node for a TreeSet. Allocated contiguously. Used for small sets of keys.

### Families

To simplify usage, related structures are grouped into "families" implementing `IBTreeFamily`:
*   `BTrees.family32`: Groups 32-bit data structures (e.g., `II`, `IO`, `OI`).
*   `BTrees.family64`: Groups 64-bit data structures (e.g., `LL`, `LO`, `OL`).

This parameterization allows applications to dynamically choose between 32-bit and 64-bit structures based on their needs.

## Design Details

### B+-Tree Architecture

The internal data structure is a variant of a B-Tree, specifically a B+-Tree.

*   **Leaf Nodes:** All keys and values reside entirely within the leaf nodes (Buckets for BTrees, Sets for TreeSets).
*   **Internal Nodes:** Keys in interior (BTree/TreeSet) nodes strictly serve to guide searches efficiently toward the correct leaf node.
*   **Deletions:** When a key is deleted, it is removed from the leaf Bucket/Set. However, this deletion is *not* propagated up the tree immediately. "Stale" keys are intentionally left in interior nodes as they still correctly guide searches, avoiding costly rebalancing operations.
*   **Balancing:** No active attempt is made to rebalance the tree after a deletion unless a Bucket becomes completely empty. Therefore, buckets might appear at differing depths over time if subjected to pathological insert/delete patterns.

### Node Sizes

Node capacities are explicitly defined to optimize the sizes of the resulting pickles stored in the database.

*   `max_leaf_size`: The maximum number of key/value pairs a Bucket or Set can hold before splitting during an insertion.
*   `max_internal_size`: The maximum number of children an internal BTree or TreeSet node can have.

These values differ based on the data types. For instance, integers pickle more efficiently than objects, so integer-based nodes can be larger:
*   `Integer`/`Integer` or `Integer`/`Float`: max leaf 120, max internal 500.
*   `Object`/`Object`: max leaf 30, max internal 250.

These values can be tuned globally or per-class by subclassing.

### Total Ordering Requirement

A critical departure from Python dictionaries is that BTrees **do not use hash codes**. Instead, they require a **strict total ordering** on their keys.

Keys must support consistent `<`, `==`, and `>` comparisons (Reflexive, Trichotomy, and Transitivity). Mixing incompatible types (like integers and strings) in the same tree or using mutable objects as keys will destroy the sorting invariant, resulting in silent failures and corrupt data.

When dealing with persistent objects as keys, one must be extremely careful, as Python's default memory-address-based comparison will break when objects are reloaded from the database at different addresses.

## Implementation Details

### C vs Python Implementations

For maximum performance, the core algorithms are implemented in C using a macro-based templating system (described in `docs/development.rst`). Macros abstract away the differences between integer, object, and float types.

A pure-Python fallback implementation is provided in `src/BTrees/_base.py` (e.g., `_Tree`, `_BucketBase`, `Bucket`, `Set`). This is used when the C extensions cannot be compiled or for testing purposes. The Python classes hook into the C extensions via `__reduce__` overrides to ensure that Python objects transparently pickle into the equivalent C types if the extensions are available.

### Search Algorithm (Binary Search)

Both internal nodes and leaf buckets use optimized binary searches to find keys. The C macros (`BTREE_SEARCH` and `BUCKET_SEARCH`) use bitwise shifts (`/ 2` via `>> 1`) instead of division for speed and rely on specific invariants (`K(lo-1) < k < K(hi)`) to efficiently locate the exact child pointer or item index.

### Conflict Resolution

Because BTrees are designed for ZODB's optimistic concurrency, they implement the `_p_resolveConflict` method. This allows the database to automatically merge concurrent modifications to the same BTree node without raising a `ConflictError`, provided the modifications don't semantically overlap (e.g., two transactions inserting different keys into the same Bucket).

The conflict resolution logic meticulously steps through iterators of the `old`, `committed`, and `new` states of a Bucket or Set, comparing keys to determine what was inserted, deleted, or changed, and builds a merged result. If it detects a "dueling" operation (e.g., both transactions modified the value of the same key, or both deleted the same key), it raises a `BTreesConflictError`.
