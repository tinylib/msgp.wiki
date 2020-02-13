Tagging a field on a struct with `msg:"fieldname,omitempty"` will cause the code generator to emit additional code to check if the field is empty (Go zero value) before writing it.  The behavior of this option generally attempts to emulate that of the [encoding/json](https://golang.org/pkg/encoding/json/) package.  Example:

```
type Example struct {
    A string `msg:"a,omitempty"`
    B int    `msg:"b,omitempty"`
    C string `msg:"c"`
}
```

In this example, A will be written if not `""`, B will be written if not `0` and C will always be written.

The omitempty option is ignored if used on a field where it is not supported.

The check for zero/empty is defined as `false`, `0`, `""`, `complex(0,0)`, `nil`, `time.Time{}` or `YourStruct{}`, according to type.  Arrays, and structs with no type name are not supported.  Note that, unlike encoding/json, named structs are supported as long as the struct is comparable.

It should be understood there are performance trade-offs when using the omitempty option.  This is because the generated code must check fields to see if they are empty, write the map header with the correct length, and then do a separate pass to write each non-empty field. (Structs with no omitempty fields do not cause this additional code to be emitted.) Feel free run the benchmarks in `_generated/omitempty_test.go` for an example of the speed difference. A 10-15% speed decrease for the case of all fields being not-empty is a reasonable estimate.  For the case of the majority of the fields being empty, it may perform significantly faster since field names and zero-length contents need not be written.

Decoding is not affected by this option.  Fields omitted from the encode with this option are simply not touched during decode.  Note that this means if you have existing code that re-uses the same struct instance, decoding into it multiple times, you'll need to zero it out (assign `YourStruct{}` to it) before decoding in order to get correct results using omitempty.
