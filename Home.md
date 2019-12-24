Welcome to the gcc-rust wiki!

General roadmap:
* [x] Link with gcc and rustc
* [x] Trivial functions
* [x] Local variables and temporaries
* [x] If/else
* [x] Match
* [x] Tuples
* [x] Basic math operators
* [x] Structs
* [x] Enums
* [x] Function calls
* [x] References and dereferences
* [x] Self-referential types
* [x] Generics
* [ ] Intrinsics
* [ ] Closures
* [ ] Arrays and slices
* [ ] Access variables, globals by name
* [ ] Static variables
* [ ] Strings
* [ ] Panics
* [ ] Complete MIR expressions/statements/terminators support
* [*] Simplify compilation
    * [*] Allow using rustc nightly https://github.com/rust-lang/rust/pull/67126
    * [*] Integrate compilation into the makefile, either with cargo or rustc
* [ ] Interoperability
    * [ ] Correct type layout
    * [ ] Correct parameter and return type ABI
    * [ ] External crate support
    * [ ] Link with core
    * [ ] Link with std
* [ ] Correct variable scope

`unimplemented!` etc.:
* TyKinds in do_convert_type:
    * [ ] Char
    * [ ] Float
    * [x] Adt
        * [x] struct
        * [x] enum
        * [x] union
    * [ ] Foreign
    * [ ] Str
    * [ ] Array
    * [ ] Slice
    * [x] RawPtr
    * [x] Ref
    * [x] FnDef
    * [ ] FnPtr
    * [ ] Dynamic
    * [ ] Closure
    * [ ] Generator
    * [ ] GeneratorWitness
    * [ ] Never
    * [x] Projection
    * [ ] UnnormalizedProjection
    * [ ] Opaque
    * [ ] Param
    * [ ] Bound
    * [ ] Placeholder
    * [ ] Infer
    * [ ] Error
* PlaceBase::Static in get_place
* ProjectionElems in get_place:
    * [x] Deref
    * [x] Field
    * [ ] Index
    * [ ] ConstantIndex
    * [ ] Subslice
    * [x] Downcast
* Most constant types in convert_operand
* BinOp::Offset in convert_rvalue
* Rvalue types in convert_rvalue:
    * [ ] Repeat
    * [x] Ref
    * [ ] Len
    * [ ] Cast
    * [ ] NullaryOp
        * [ ] SizeOf
        * [ ] Box
    * [x] UnaryOp
        * [x] Not
        * [x] Neg
    * [x] Discriminant
    * [ ] Aggregate
* Statement types in convert_basic_block:
    * [x] SetDiscriminant
    * [ ] InlineAsm
    * [x] FakeRead (ignored)
    * [x] Retag (ignored)
    * [x] AscribeUserType (ignored)
* Terminator types in convert_basic_block:
    * [x] Unreachable
    * [ ] Call (panics currently ignored)
    * [ ] Assert (currently skipped)
    * [ ] FalseEdges
    * [ ] FalseUnwind
    * [ ] Drop
    * [ ] DropAndReplace
    * [ ] Resume
    * [ ] Abort
    * [ ] Yield
    * [ ] GeneratorDrop