# Chess Engine in Rust

The starting point of a chess engine I am writing in Rust, which I am learning as I go.

## Why it matters

A chess engine is a demanding way to learn a systems language: it needs a compact board representation, fast move generation and a search that runs millions of positions, which is exactly where Rust's speed and safety guarantees pay off. This repository tracks that learning from the first line.

## Status

The engine itself is not written yet.

- `src/main.rs` is the Cargo starter program and prints `Hello, world!`.
- `Learning/` holds my practice files. `learn.cpp` is a singly linked list in C++ (insert at the front, at the end and at a position, and print), and `learn.rs` is a first Rust program. I am keeping this folder as a record of the learning.

## Quick start

Needs the Rust toolchain (`rustup`, Rust 1.85 or newer for the 2024 edition).

```bash
git clone https://github.com/MuditAtrey/Chess-Engine-using-RUST.git
cd Chess-Engine-using-RUST
cargo run
```

## Project structure

```
src/main.rs        entry point of the engine (currently the Cargo starter program)
Cargo.toml         package manifest, Rust 2024 edition, no dependencies yet
Learning/          practice files in Rust and C++
test.py            a small Python scratch file
```

## Tech used

- Rust (2024 edition) with Cargo
- C++ for the practice file in `Learning/`
