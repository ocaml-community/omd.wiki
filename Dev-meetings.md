## 2020-06-23

### 2.0 release

- Include extensions or stick to standard markdown?
- What to do with the "tag" support?
- Expose an AST in the library or a module signature for the client (or both)?
- Who will take care of publishing OPAM package?
- Minimum OCaml version?

### Post 2.0

- Extension API
- Unicode
- Parser/Lexer improvements

### General discussion about extensions

- Hard code a number of extensions?
- Allow user to write their own extensions?
- Fix a number of extensions, but have them being optional?
- No extensions?
- Expose concrete AST? If yes, then every time we add an extension it needs to be added to the backend.
  Maybe better to expose a backend *signature*, plus a number of backends. In principle the signature will
  have to support the operations needed by the core and *all* extensions. When adding an extension, the backend
  signature will have to be extended which means a backwards-incompatible change.
- A more extensible approach would be to use objects and class types for backends instead of modules.