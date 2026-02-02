# FastData Contract Example

Exposing `__fastdata_kv` method for [FastData](https://github.com/fastnear/fastdata-indexer) indexers

## Build

```bash
cargo build --target wasm32-unknown-unknown --release
```

## Deploy

```bash
near contract deploy <account-id> use-file target/wasm32-unknown-unknown/release/fd.wasm without-init-call network-config mainnet sign-with-keychain send
```
