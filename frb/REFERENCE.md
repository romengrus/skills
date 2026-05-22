# FRB Reference

Quick-reference for flutter_rust_bridge v2. See [SKILL.md](SKILL.md) for architecture & patterns.

## CLI

```bash
flutter_rust_bridge_codegen generate [--watch]   # after api/ changes
flutter_rust_bridge_codegen create my_app         # new project
flutter_rust_bridge_codegen integrate             # add Rust to existing Flutter
flutter_rust_bridge_codegen build-web [--release] # WASM
```

## Config (`flutter_rust_bridge.yaml`)

```yaml
rust_input: crate::api
rust_root: rust/
dart_output: lib/rust
enable_lifetime: true
type_64bit_int: true # i64/u64 → int instead of BigInt
parse_const: true
default_rust_opaque_codec: nom
```

## `#[frb]` Attributes

| Attribute                     | Target      | Effect                               |
| ----------------------------- | ----------- | ------------------------------------ |
| `#[frb(sync)]`                | fn          | Dart call sync (no `Future`)         |
| `#[frb(init)]`                | fn          | Auto-runs on `RustLib.init()`        |
| `#[frb(opaque)]`              | struct      | Dart gets handle, fields hidden      |
| `#[frb(getter)]`              | method      | Dart property getter                 |
| `#[frb(setter)]`              | method      | Dart property setter                 |
| `#[frb(ignore)]`              | item        | Exclude from generated Dart          |
| `#[frb(serialize)]`           | fn/method   | SSE codec (faster for small objects) |
| `#[frb(stream_dart_await)]`   | fn          | Await Rust fn before stream usable   |
| `#[frb(name = "x")]`          | item        | Rename Dart symbol                   |
| `#[frb(positional)]`          | fn          | Positional Dart args                 |
| `#[frb(default = "val")]`     | param       | Default Dart param value             |
| `#[frb(non_final)]`           | field       | Mutable field in Dart class          |
| `#[frb(proxy)]`               | method      | Expose opaque field as sub-object    |
| `#[frb(mirror(Type))]`        | struct/enum | Mirror external crate type           |
| `#[frb(dart_metadata=(...))]` | item        | Dart annotations                     |

Deprecated (do not use): `#[frb(ui_state)]`, `#[frb(ui_mutation)]`.

## Opaque vs Non-Opaque

| Dart needs...         | Opaque? | Example            |
| --------------------- | ------- | ------------------ |
| Read fields           | No      | `Model`, `Habit`   |
| Create & send to Rust | No      | `Msg` enum         |
| Call methods only     | Yes     | `App` runtime      |
| Not at all            | N/A     | `internal/` traits |

Structs the UI reads are non-opaque (auto-serialized to Dart). Structs the UI only calls methods on are opaque (Dart gets a handle). Structs Dart never touches stay in `internal/`.

## Type Mappings

### Primitives & Strings

| Rust                                   | Dart                            |
| -------------------------------------- | ------------------------------- |
| `i8`, `i16`, `i32`, `u8`, `u16`, `u32` | `int`                           |
| `i64`, `u64`                           | `BigInt` (or `int` with config) |
| `f32`, `f64`                           | `double`                        |
| `bool`                                 | `bool`                          |
| `()`                                   | `void`                          |
| `String`, `&str`                       | `String`                        |
| `Vec<u8>`                              | `Uint8List`                     |

### Collections

| Rust           | Dart                      |
| -------------- | ------------------------- |
| `Vec<T>`       | `List<T>`                 |
| `HashSet<T>`   | `Set<T>`                  |
| `HashMap<K,V>` | `Map<K,V>`                |
| `(A, B, C)`    | `(A, B, C)` Dart 3 Record |

### Option & Result

| Rust                       | Dart                     |
| -------------------------- | ------------------------ |
| `Option<T>`                | `T?`                     |
| `Result<T, anyhow::Error>` | throws `AnyhowException` |
| `Result<T, MyEnum>`        | throws `MyEnum` subtypes |

### Enums

| Rust                                  | Dart                     |
| ------------------------------------- | ------------------------ |
| `enum Simple { A, B }`                | `enum Simple { a, b }`   |
| `enum WithFields { A { x: i32 }, B }` | `sealed class` hierarchy |

Rust enums with data fields (`enum Msg { AddHabit { title: String } }`) generate `@freezed` sealed Dart classes. Requires `freezed_annotation`, `freezed`, and `build_runner` in `pubspec.yaml`. After codegen, run:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Without this step, the generated Dart won't compile.

### Structs

| Rust                               | Dart                                |
| ---------------------------------- | ----------------------------------- |
| `struct S { pub x: i32 }`          | `class S { final int x; }`          |
| `#[frb(opaque)] struct S`          | opaque handle                       |
| `#[frb(non_final)] pub x: i32`     | mutable `int x;`                    |
| tuple struct `S(pub f64, pub f64)` | `class S { double field0, field1 }` |

### Functions

| Rust                        | Dart            |
| --------------------------- | --------------- |
| `fn f() -> T`               | `Future<T> f()` |
| `#[frb(sync)] fn f() -> T`  | `T f()`         |
| `async fn f() -> T`         | `Future<T> f()` |
| `fn f(sink: StreamSink<T>)` | `Stream<T> f()` |

**⚠️ `StreamSink` replaces the return type.** `fn new(sink: StreamSink<Model>) -> Result<Self, E>` loses `Result<Self, E>` entirely — Dart only gets `Stream<Model>`. To return both a handle and a stream, split into a fallible constructor (`fn new(db_path) -> Result<Self, E>`) and a separate `fn init_stream(sink: StreamSink<Model>)`.

**⚠️ `&str` return becomes `void`.** While `&str` as a parameter maps to `String`, returning `&str` is silently downgraded to `()` (Dart `void`) with a log warning. Always return `String` from FRB-exposed methods.

**⚠️ `fn new()` without `#[frb(sync)]` becomes `newInstance`.** On opaque types, a non-sync `fn new()` is renamed to `static Future<T> newInstance()` in Dart — `new` is a Dart reserved word and can't be a static method name. With `#[frb(sync)]` it becomes a true Dart constructor (`factory T()`) instead.

### Callbacks

| Rust                                    | Dart                            |
| --------------------------------------- | ------------------------------- |
| `impl Fn() -> DartFnFuture<T>`          | `Future<T> Function()`          |
| `impl Fn(String) -> DartFnFuture<bool>` | `Future<bool> Function(String)` |

## Not Bridged

| Type                         | Workaround                             |
| ---------------------------- | -------------------------------------- |
| `DateTime`/`chrono`          | `String` "YYYY-MM-DD", parse in Dart   |
| Closures with mutable state  | `DartOpaque` or restructure            |
| Generics with complex bounds | Keep in Rust, expose concrete wrappers |
| `&mut` in public API         | `&mut self` on opaque types            |
| Non-`pub` fields             | Invisible to Dart                      |
| `RefCell`, `Rc`, `!Send`     | Wrap in `Mutex` or `RwLock`            |

## Codec

| Codec             | Best for                  | Enable                  |
| ----------------- | ------------------------- | ----------------------- |
| Default (CST/DCO) | Large binary, general use | Default — no annotation |
| SSE               | Many small objects        | `#[frb(serialize)]`     |

## Web / WASM

```bash
flutter_rust_bridge_codegen build-web [--release]
flutter run -d chrome
```

```toml
[dependencies]
flutter_rust_bridge = { version = "2", features = ["wasm"] }
```

Rust code identical all platforms. HTTP: `reqwest` native, `gloo-net` WASM.

## Pattern Reference

### Structs & Methods

```rust
pub struct Counter { pub value: i32 }
impl Counter {
    pub fn new_counter(initial_value: i32) -> Counter { Counter { value: initial_value } }
    pub fn increment(&self, amount: i32) -> i32 { self.value + amount }
    pub fn max_value() -> i32 { i32::MAX }  // static — no &self
    #[frb(getter)]
    pub fn display(&self) -> String { format!("Counter({})", self.value) }
}
```

- `new_counter` → `Counter.newCounter()` (named constructor)
- `&self` methods → instance. No `&self` → static.

### Enums

```rust
pub enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
    Point,
}
```

```dart
Shape_Circle(radius: 3.0)
switch (shape) {
  case Shape_Circle(:final radius): print('r=$radius');
  case Shape_Rectangle(:final width, :final height): print('w=$width');
  case Shape_Point(): print('point');
}
```

### Traits as Base Classes

```rust
pub trait Animal { fn speak(&self) -> String; fn name(&self) -> String; }

#[frb(opaque)]
pub struct Dog { pub name: String }
impl Dog {
    #[frb(serialize)] pub fn create(name: String) -> Self { Dog { name } }
}
impl Animal for Dog {
    #[frb(serialize)] fn speak(&self) -> String { "Woof!".into() }
    #[frb(serialize)] fn name(&self) -> String { self.name.clone() }
}
#[frb(serialize)]
pub fn make_sound(animal: &dyn Animal) -> String {
    format!("{} says {}", animal.name(), animal.speak())
}
```

Trait params (`&dyn Trait`) accept any opaque implementor. `#[frb(serialize)]` on trait methods + constructors.

### Mirroring External Types

```rust
pub use some_external_crate::{Config, Mode};
#[frb(mirror(Config))]
pub struct _Config { pub name: String, pub mode: Mode, pub debug: bool }
#[frb(mirror(Mode))]
pub enum _Mode { Release, Debug }
pub fn get_config() -> Config { some_external_crate::default_config() }
```

Mirror placeholder must match external type's fields exactly.

### Lifetimes

Enable: `enable_lifetime: true`. Structs must be `#[frb(opaque)]`, methods `#[frb(serialize)]`.

```rust
#[frb(opaque)] pub struct OwnedData { value: String }
#[frb(opaque)] pub struct BorrowedView<'a> { data: &'a OwnedData }
impl OwnedData {
    #[frb(serialize)] pub fn create(value: String) -> Self { OwnedData { value } }
    #[frb(serialize)] pub fn view<'a>(&'a self) -> BorrowedView<'a> { BorrowedView { data: self } }
}
impl BorrowedView<'_> {
    #[frb(serialize)] pub fn read(&self) -> String { self.data.value.clone() }
}
```

### Dart Opaque

```rust
use flutter_rust_bridge::DartOpaque;
pub fn store_and_return(opaque: DartOpaque) -> DartOpaque { opaque }
```
