# simple-sync-kit

Tiny stats library for build scripts.

## Why

I kept writing the same helper in every project, so I finally cleaned it up and published it.

## Features

- Zero dependencies, single file
- Colored output when the terminal supports it
- Clear progress output for long runs
- Works well with pipes
- Sensible defaults, everything configurable

## Getting started

```bash
cargo install soft-mark
```

## Usage

```rust
from soft_mark import run

run('input.txt')
```

## Roadmap

- Support additional output formats
- Improve error messages for common mistakes

## License

MIT
