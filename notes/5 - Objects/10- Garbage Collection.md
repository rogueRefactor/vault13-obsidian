# Garbage Collection

JavaScript manages memory automatically. Objects are allocated when created, and the garbage collector later frees memory for objects that are no longer reachable.

The programmer does not manually allocate and release memory as in lower-level languages. Instead, the runtime tracks whether values can still be reached through variables, object properties, closures, or other references.

When an object has no remaining path from active code, it becomes eligible for garbage collection. The exact timing is controlled by the engine, not by the programmer.

The practical lesson is to avoid keeping unnecessary references alive. If long-lived objects keep references to large data structures, the garbage collector must treat those structures as still reachable.
