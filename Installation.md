# Installation Guide

Advanced installation methods and platform-specific configurations. For basic installation, see the [main README](https://github.com/grok-rs/waitup#readme).

## Platform-Specific Edge Cases

### Alpine Linux

```bash
apk add rust cargo git musl-dev
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

### Windows

**PowerShell (recommended):**
```powershell
winget install Rustlang.Rustup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

**WSL2 with cross-platform support:**
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

### Older Linux Distributions

For systems with older glibc versions, use static linking:

```bash
rustup target add x86_64-unknown-linux-musl
cargo install --path . --target x86_64-unknown-linux-musl
```

## Cross-Compilation

```bash
cargo install cross

# Linux static binary (portable)
cross build --target x86_64-unknown-linux-musl --release

# Windows from Linux
cross build --target x86_64-pc-windows-gnu --release

# macOS Intel
cross build --target x86_64-apple-darwin --release

# macOS ARM (M1/M2)
cross build --target aarch64-apple-darwin --release

# Linux ARM64 (Raspberry Pi, etc.)
cross build --target aarch64-unknown-linux-gnu --release

# Output in target/<architecture>/release/waitup
```

## Shell Completions

**Bash:**
```bash
# System-wide
sudo waitup --generate-completion bash > /usr/share/bash-completion/completions/waitup

# User-specific
mkdir -p ~/.local/share/bash-completion/completions
waitup --generate-completion bash > ~/.local/share/bash-completion/completions/waitup
```

**Zsh:**
```bash
mkdir -p ~/.local/share/zsh/site-functions
waitup --generate-completion zsh > ~/.local/share/zsh/site-functions/_waitup
```

**Fish:**
```bash
waitup --generate-completion fish > ~/.config/fish/completions/waitup.fish
```

**PowerShell:**
```powershell
waitup --generate-completion powershell | Out-File -FilePath waitup.ps1
. ./waitup.ps1
```

## Build Optimizations

**Native CPU optimization:**
```bash
RUSTFLAGS="-C target-cpu=native" cargo install --path . --release
```

**Smaller binary size:**
```bash
RUSTFLAGS="-C link-arg=-s" cargo build --release
```

**LTO (Link Time Optimization):**
```bash
# Already enabled in Cargo.toml release profile
cargo build --release
```

## Docker Multi-Stage Build

Custom Dockerfile for your application:

```dockerfile
FROM rust:1.70-alpine as builder
RUN apk add --no-cache musl-dev git
WORKDIR /build
RUN git clone https://github.com/grok-rs/waitup.git && \
    cd waitup && \
    cargo build --release

FROM alpine:latest
RUN apk add --no-cache ca-certificates
COPY --from=builder /build/waitup/target/release/waitup /usr/local/bin/
ENTRYPOINT ["waitup"]
```

## Troubleshooting

**Command not found after installation:**
```bash
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**OpenSSL errors on older systems:**
```bash
# Use vendored OpenSSL
cargo install --path . --features vendored-openssl
```

**Permission denied for completions:**
```bash
# Use user directories instead of system-wide
mkdir -p ~/.local/share/bash-completion/completions
waitup --generate-completion bash > ~/.local/share/bash-completion/completions/waitup
```

**Rust version too old:**
```bash
rustup update stable
rustup default stable
```

**Docker build fails with network errors:**
```bash
docker build --network=host -t waitup .
```

**Build fails on low-memory systems:**
```bash
# Reduce parallel compilation
cargo build --release -j 1
```

## Verification

```bash
waitup --version
waitup google.com:80 --timeout 5s
```

## Updating

```bash
cd waitup
git pull origin main
cargo install --path . --force
```

## Uninstalling

```bash
cargo uninstall waitup
rm -f ~/.local/share/bash-completion/completions/waitup
rm -f ~/.local/share/zsh/site-functions/_waitup
rm -f ~/.config/fish/completions/waitup.fish
```
