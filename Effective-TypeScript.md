# Effective TypeScript

* The TS compiler typechecks _and_ transpiles
* Code with compiler errors generally still compiles
* Types don't exist at runtime (but classes do)
* Types are "erasable", meaning they're removed at compilation
* Type operations can't convert runtime types
* TS types don't affect runtime performance
* TS's types are "open", not "sealed"/"precise". This means functions can be called with more than what's defined, including objects with additional properties.

Structural typing advantage: Define a narrower interface than you'll likely use to make it easier to mock in testing.

```ts
type Database = {
  runQuery: (query: string) => unknown[];
}
function listBooks(database: Database){ // Use this instead of the full type with everything it might have.
  return database.runQuery(someQuery);
}
```

* `any` is bad because it's:
  * Not type-checked
  * Turns off type-checking for anything that uses the value (allowing it to break contracts)
  * Turns off language server features for text editors
  * Hides your type design
* TypeScript comes with two executables: `tsc` (the compiler) and `tsserver` (the language server editors use)
* Use `tsserver` to help figure out what type TS thinks something is. This is done by mousing over in VS Code or using the show documentation command in other editors.
* When you want to know what types something takes, use go to definition
* A type is a set of possible values (domain). `never` has no values, literals (also called "unit types") have one value, `unknown` is the universal set
* "Assignable" either means "member of" (for values) or "subset of" (for types). "Extends" also means "subset of."
* An intersection type is the union of the properties of the objects

Differences between type and value code:

* Symbols after `type` or `interface` are usually type space code, symbols after `const` or `let` value space code. Sometimes you can alternate between them (`:`, `as`).
* `instanceof` is value-level code
* `typeof` only works on values, but works in type-level or value-level code. In type-level code, it takes a value and returns its TS type. With value-level code, it returns its JS type.
* `class` is a type and a value
* The property accessor `[]` in value-level code gives you the value of a key, in type-level code it gives you the type of a key.
* `&` and `|` are bitwise operators in value-level, intersection and union in type-level
* `this` is the current context in JavaScript, it's the TS type of the `this` value
* `as const` narrows the inferred types of an object
* `extends` subclasses in value space, but either makes something a subset or places a constraint on a generic (eg `list<SomeResponse extends Response>` in type-level code
* `in` is either looping over keys in value-level code or creating a mapped type in type-level code
* `!` as a prefix is boolean negation, `!` as a suffix is a non-null assertion and takes null out of the type

---

* Type declarations and type assertions achieve the same thing, but one makes your code typesafe and the other overrules the typechecker
* Use return types to cast a return value as a type, not `as`!
* `as` will cast if one type is a subset of another, but not otherwise.
