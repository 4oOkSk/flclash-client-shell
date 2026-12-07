# rust_api

Flutter Rust Bridge integration for the client's native IPC helpers. Cargokit builds the Rust library as part of the host Flutter build.

- Rust API: `rust/src/api/` · Generated Dart bindings: `lib/src/rust/` · Entry point: `lib/rust_api.dart` · Config: `flutter_rust_bridge.yaml`

After changing the exposed Rust API, regenerate bindings with `flutter_rust_bridge_codegen generate` (do not hand-edit generated files). Desktop IPC ownership is in [lib/core/desktop](../../lib/core/desktop/).
