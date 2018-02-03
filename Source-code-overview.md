This is a brief and rough overview of how the core of this library works, to assist anyone reading the source code for the first time.

# Useful background knowledge

1. The **`ast`** module of the Python standard library, for parsing, traversing, and modifying source code. You don't need to know the details of this in advance, but you should know that [this](https://greentreesnakes.readthedocs.io/en/latest/index.html) is a great resource for learning about it if necessary, as the official documentation is not very helpful.
2. **Code objects**: every function in Python has a `__code__` attribute pointing to a special internal code object. This contains the raw instructions for executing the function. A locally defined function (i.e. a `def` inside a `def`) can have multiple separate instances, but they all share the same code object, so this is the key used for storing/finding metadata for functions.
3. **Frame objects**: sometimes referred to as the frame of execution, this is another special python object that exists for every function call that is currently running. It contains local variables, the code object that is being run, a pointer to the previous frame on the stack, and more. It's used as the key for data for the current call.

# When a function is decorated [`BirdsEye.trace_function`]

1. [`TracedFile.__init__`] The entire file is parsed using the standard `ast` module. The tree is modified so that every expression is wrapped in two function calls `_NodeVisitor.visit_expr` and every statement is wrapped in a `with` block [`_NodeVisitor.visit_stmt`].
2. [`BirdsEye.compile`] An `ASTTokens` object is created so that the positions of AST nodes in the source code are known.
3. The modified tree is compiled into a code object. Inside this we find is the code object corresponding to the function being traced.
4. The `__globals__` of the function are updated to contain references to the functions that were inserted into the tree in step 1.
5. A new function object is created that's a copy of the original function except with the new code object.
6. An HTML document is constructed where the expressions and statements of the source are wrapped in `<span>`s.
7. A `Function` row is stored in the database containing the HTML and other metadata about the function.
8. A `CodeInfo` object is kept in memory to keep track of metadata about the function.

# When a function runs

1. When the first statement of the function runs, the tracer notices that it's the first statement and calls `TreeTracerBase._enter_call`. A new `FrameInfo` is created and associated with the current frame.
2. [`BirdsEye.enter_call`] The arguments to the function are noted and stored in the `FrameInfo`. If the parent frame is also being traced, this is noted as an inner call of the parent call.
3. A `_StmtContext` is created for every statement in the function. These lead to calling `BirdsEye.before_stmt` and `BirdsEye.after_stmt`.
4. For every expression in the function call, `BirdsEye.before_expr` and `BirdsEye.after_expr` are called. The values of expressions are expanded in `NodeValue.expression` and stored in an `Iteration`, belonging either directly to the current `FrameInfo` (if this is at the top level of the function) or indirectly via an `IterationList` (if this is inside a loop).
5. When the function call ends, `BirdsEye.exit_call` is called. The data from the current `FrameInfo` is gathered and stored in the database in a new `Call` row.
