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
* [ ] Enums
* [ ] Access variables, globals by name
* [ ] Function calls
* [ ] References and dereferences
* [ ] Static variables
* [ ] Recursive types
* [ ] Strings
* [ ] Panics
* [ ] Complete MIR expressions/statements/terminators support
* [ ] Simplify compilation
    * [ ] Allow using rustc nightly https://github.com/rust-lang/rust/pull/67126
    * [ ] Integrate compilation into the makefile, either with cargo or rustc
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
    * [ ] Adt
        * [ ] struct
        * [ ] enum
        * [ ] union
    * [ ] Foreign
    * [ ] Str
    * [ ] Array
    * [ ] Slice
    * [ ] RawPtr
    * [ ] Ref
    * [ ] FnDef
    * [ ] FnPtr
    * [ ] Dynamic
    * [ ] Closure
    * [ ] Generator
    * [ ] GeneratorWitness
    * [ ] Never
    * [ ] Projection
    * [ ] UnnormalizedProjection
    * [ ] Opaque
    * [ ] Param
    * [ ] Bound
    * [ ] Placeholder
    * [ ] Infer
    * [ ] Error
* PlaceBase::Static in get_place
* ProjectionElems in get_place:
    * [ ] Deref
    * [ ] Field for any base type that isn't a tuple
    * [ ] Index
    * [ ] ConstantIndex
    * [ ] Subslice
    * [ ] Downcast
* Most constant types in convert_operand
* BinOp::Offset in convert_rvalue
* Rvalue types in convert_rvalue:
    * [ ] Repeat
    * [ ] Ref
    * [ ] Len
    * [ ] Cast
    * [ ] NullaryOp
        * [ ] SizeOf
        * [ ] Box
    * [ ] UnaryOp
        * [ ] Not
        * [ ] Neg
    * [ ] Discriminant
    * [ ] Aggregate
* Statement types in convert_basic_block:
    * [ ] FakeRead
    * [ ] SetDiscriminant
    * [ ] InlineAsm
    * [ ] Retag
    * [ ] AscribeUserType
* Terminator types in convert_basic_block:
    * [ ] Resume
    * [ ] Abort
    * [ ] Unreachable
    * [ ] Drop
    * [ ] DropAndReplace
    * [ ] Call
    * [ ] Assert (currently skipped)
    * [ ] Yield
    * [ ] GeneratorDrop
    * [ ] FalseEdges
    * [ ] FalseUnwind
