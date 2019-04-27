# Build

Dystopia has a binary `dytp` which potentially contains gateway, node and cloud features.
If you want all features into it, build by below.
```bash
cargo build --release --features all
```

You can choice a feature by below. It reduces a binary size when you specify a feature.
```bash
# The binary contains gateway feature
cargo build --release --features gateway

# The binary contains node feature
cargo build --release --features node

# The binary contains cloud feature
cargo build --release --features cloud
```

# Install

TBD (Use the built binary, docker image or download from GitHub release)