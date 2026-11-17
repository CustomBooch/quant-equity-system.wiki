# rust_core

Rust with no third-party crates: the order planner and pre-trade checks (the engine's last send gate, fail closed), release verification
(`contracts/RELEASE_V1.md`, streaming sha256), and in-process kernels the Python package loads through ctypes, each bit-identical to its Python reference.

```bash
cargo test --manifest-path rust_core/Cargo.toml
cargo run --release --manifest-path rust_core/Cargo.toml -- verify-release contracts/examples/release_example_v1
tools/py -m quant kernels build            # cargo build --release --lib; installs the library with a stamp of the sources it was built from
tools/py -m quant kernels status
```

The library is installed outside the repository (`QUANT_RUST_CORE_DLL`, default under the user's local application data). When it is missing or
stale, the Python references run instead; the engine refuses to send without the pre-trade check.
