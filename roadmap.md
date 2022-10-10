## Milestone 1 (completed 4/1/22)

- [x] Arrow Functions
- [x] ** operator for pow
- [x] If (curly brackets implemented, need single statement with semicolon variant)
- [x] For Loops - iterators. (Need to see how the table without pairs call works with the MoonSharp default iterator)
- [x] For Loops - C style with conditions. (New parser concept).
- [x] do/while loops (try and make not conflict with lua’s do-end scope blocks).
- [x] While loops
- [x] Repeat loops
- [x] Functions with curly bracket { } syntax 
- [x] Single-line comments
- [x] Multiline comments
- [x] let/var alias for local
- [x] Tables using ‘:’
- [x] String literal keys for table init syntax
- [x] Square bracket list syntax 
- [x] Ternary Expression (CLike only)
- [x] Unary ! negation (TBC)
- [x] && (alias for and)
- [x] || (alias for or)
- [x] Compound assignment *= += -= /= **= ..= %=
- [x] Overloaded + operator that tries to coerce to string if it isn’t a number
- [x] .. replaced with + operator
- [x] Label syntax (CLike only)
- [x] Increment/Decrement shorthand. CLike only, breaks Lua comments


## Milestone 2 (completed 4/5/22)

- [x] Template literals `` (equivalent to `$""` + multiline support in c#)
- [x] Replace `#` with `.length`, free # for other uses
- [x] Ditch Moonsharp’s `| lambda |` syntax, free pipe for bitwise & implement bitwise operators
- [x] Nill coalescing operators
  - [x] `??=` (nill coalescing assignment)
  - [x] `?!=` (inverse nill coalescing assignment)
  - [x] `?.` (nill coalescing member access)
  - [x] `?[]` (nill coalescing element access)
  - [x] `??` (nill coalescing)
  - [x] `?!` (inverse nill coalescing)
- [x] `null` as alias for `nil`
- [x] `this` as alias for `self`

## Milestone 3 (completed 5/5/22)

- [x] declaration hoisting.
- [x] implicit "self/this". Spec in draft, see [Implicit this proposal](implicit_this_proposal) for details
- [x] self call with dot instead of double colon. Specced in implicit "self/this".
- [x] annotations. See [Annotation proposal](Annotation-Proposal) for details.
- [x] default params. See [#18](../pull/18)

## Milestone 4 (started 5/6/22)
- [x] switch
- [ ] razor-esque syntax, templating library. See [Razor like templating proposal](razor_like_templating_proposal) for details
- [x] preprocessor See [Preprocessor proposal](preprocessor_proposal)
- [x] first-class ranges See [Ranges proposal](ranges_proposal)
- [x] prototype methods `"TEST".lower()`

## Milestone 5 (completed 6/3/22) - ~~1.0 FEATURE FREEZE~~
- [x] class syntax, oop extensions. See [Object oriented extensions proposal](oop_proposal) for details.
- [x] enums. See [Enum proposal](enum_proposal) for details.
- [x] max instructions limit

## Milestone 6 (completed 10/10/22)
- [x] string lib refactor, remove legacy kopilua interop
- [x] `static` fields in classes, `static` classes See [Static classes proposal](static_classes_proposal) for details.
- [x] support `this` reference in fields
- [x] `sealed` classes
- [x] `public`, `private` fields, functions in classes & mixins
- [x] allow class fields declaration without explicit assignment (implicit `nil` value) `class C { private a, b, c }`
- [x] expose class/mixin shape in public API

## Milestone 7 (in planning)
- improve default `tostring()` implementation of classes, mixins and enums
- `using`/`static require`
- `package`/`namespace` on file level

## Milestone 8 (in planning)
- gradual types
- generic types, generic classes `class C<T1, T2..>`

## Backlog
- bytecode optimisation with statically resolved types
- `private static` fields in classes
- `public`/`internal` classes, mixins, enums
- try/catch