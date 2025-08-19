# Installation Guide

This guide covers all methods to install waitup on different platforms and environments.

## Prerequisites

- **Rust toolchain** (1.70.0 or later) - for building from source
- **Git** - for cloning the repository
- **Docker** (optional) - for containerized usage

## Quick Install

The fastest way to get started:

```bash
# Clone and install in one step
git clone https://github.com/grok-rs/waitup.git && cd waitup && cargo install --path .

# Verify installation
waitup --version
```

## Installation Methods

### 📦 From Source (Recommended)

**Step 1: Clone the repository**
```bash
git clone https://github.com/grok-rs/waitup.git
cd waitup
```

**Step 2: Build and install**
```bash
cargo install --path .
```

**Step 3: Verify installation**
```bash
waitup --help
waitup --version
```

### 🐳 Docker Installation

#### Option 1: Build Standard Image

```bash
# Build the standard image
docker build -t waitup .

# Test it works
docker run --rm waitup --version
```

#### Option 2: Build Alpine Image (Recommended)

```bash
# Build Alpine image (smaller size ~10MB)
docker build -f Dockerfile.alpine -t waitup:alpine .

# Test it works
docker run --rm waitup:alpine --version
```

#### Option 3: Use in Your Dockerfile

```dockerfile
# Multi-stage build example
FROM rust:1.70 as builder
WORKDIR /app
COPY . .
RUN cargo build --release

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/waitup /usr/local/bin/waitup
ENTRYPOINT ["waitup"]
```

### 🔧 Development Installation

For contributing or development:

```bash
# Clone with full history
git clone https://github.com/grok-rs/waitup.git
cd waitup

# Install development dependencies
cargo build

# Run tests
cargo test

# Install for development (force reinstall)
cargo install --path . --force
```

## Platform-Specific Instructions

### Linux

**Ubuntu/Debian:**
```bash
# Install Rust (if needed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

**CentOS/RHEL/Fedora:**
```bash
# Install Rust (if needed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# Install build tools (if needed)
sudo yum groupinstall "Development Tools"  # CentOS/RHEL
sudo dnf groupinstall "Development Tools"  # Fedora

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

**Alpine Linux:**
```bash
# Install dependencies
apk add rust cargo git

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

### macOS

**Using Homebrew (install Rust first):**
```bash
# Install Rust
brew install rust

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

**Using rustup:**
```bash
# Install Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

### Windows

**Using rustup:**
```powershell
# Install Rust (download from https://rustup.rs/)
# Or use winget:
winget install Rustlang.Rustup

# Install waitup
git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

**Using WSL2 (recommended):**
```bash
# In WSL2, follow Linux instructions
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

git clone https://github.com/grok-rs/waitup.git
cd waitup
cargo install --path .
```

## Cross-Compilation

Build for different targets:

```bash
# Install cross-compilation tool
cargo install cross

# Build for different platforms
cross build --target x86_64-unknown-linux-musl --release      # Linux static
cross build --target x86_64-pc-windows-gnu --release          # Windows
cross build --target x86_64-apple-darwin --release            # macOS Intel
cross build --target aarch64-apple-darwin --release           # macOS ARM
cross build --target aarch64-unknown-linux-gnu --release      # Linux ARM64
```

## Post-Installation Setup

### Shell Completions

Enhance your command-line experience:

**Bash (system-wide):**
```bash
sudo waitup --generate-completion bash > /usr/share/bash-completion/completions/waitup
```

**Bash (user-specific):**
```bash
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

**PowerShell (Windows):**
```powershell
waitup --generate-completion powershell > waitup.ps1
```

### Environment Configuration

Set default values to avoid repetitive flags:

```bash
# Add to your shell profile (.bashrc, .zshrc, etc.)
export WAITUP_TIMEOUT=60s
export WAITUP_INTERVAL=2s

# Now you can use shorter commands
waitup db:5432  # Uses your defaults
```

### PATH Configuration

Ensure waitup is in your PATH:

```bash
# Add to ~/.bashrc, ~/.zshrc, etc.
export PATH="$HOME/.cargo/bin:$PATH"

# Reload your shell
source ~/.bashrc  # or source ~/.zshrc
```

## Verification

Test your installation:

```bash
# Check version
waitup --version

# Test basic functionality
waitup google.com:80 --timeout 5s

# Verify completions (if installed)
waitup <TAB><TAB>  # Should show available options
```

## Performance Optimizations

For optimal performance, build with optimizations:

```bash
# Build with maximum optimizations
RUSTFLAGS="-C target-cpu=native" cargo install --path . --release

# Or use the pre-configured release profile
cargo build --release
cp target/release/waitup ~/.cargo/bin/
```

## Troubleshooting Installation

### Common Issues

**"Command not found" after installation:**
```bash
# Ensure Cargo's bin directory is in your PATH
echo 'export PATH="$HOME/.cargo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

**Permission denied for shell completions:**
```bash
# Use user-specific directories instead of system-wide
mkdir -p ~/.local/share/bash-completion/completions
waitup --generate-completion bash > ~/.local/share/bash-completion/completions/waitup
```

**Docker build fails:**
```bash
# Ensure you have the latest base images
docker pull rust:1.70
docker pull debian:bookworm-slim

# Clear Docker cache if needed
docker system prune -f
```

**Rust version too old:**
```bash
# Update Rust to latest version
rustup update stable
rustup default stable
```

**Build errors on older systems:**
```bash
# Update build tools
sudo apt update && sudo apt upgrade build-essential  # Ubuntu/Debian
sudo yum update gcc                                   # CentOS/RHEL
```

## Updating waitup

To update to the latest version:

```bash
# Pull latest changes
cd waitup
git pull origin main

# Reinstall
cargo install --path . --force
```

## Uninstalling

To remove waitup:

```bash
# Remove the binary
cargo uninstall waitup

# Or manually remove
rm ~/.cargo/bin/waitup

# Remove shell completions (if installed)
rm ~/.local/share/bash-completion/completions/waitup
rm ~/.local/share/zsh/site-functions/_waitup
rm ~/.config/fish/completions/waitup.fish
```

## Next Steps

- [📚 See Examples](Examples) for usage patterns
- [⚙️ Check CLI Reference](CLI-Reference) for all available options
- [🐳 Docker Integration](Docker-and-Kubernetes) for container usage