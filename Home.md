# waitup Wiki

Welcome to the **waitup** documentation! waitup is a modern TCP port checker and service health monitor designed for Docker, Kubernetes, CI/CD pipelines, and microservices orchestration.

## Quick Navigation

### Getting Started
- [📦 Installation Guide](Installation) - Install waitup on your platform
- [🚀 Quick Start Examples](Examples#quick-start) - Get up and running in minutes

### Usage Documentation
- [⚙️ CLI Reference](CLI-Reference) - Complete command-line interface documentation
- [📚 API Reference](API-Reference) - Rust library usage for developers
- [🔧 Configuration](Configuration) - Environment variables and settings
- [📝 Examples](Examples) - Real-world usage patterns and recipes

### Integration Guides
- [🐳 Docker & Kubernetes](Docker-and-Kubernetes) - Container orchestration integration
- [🔍 Troubleshooting](Troubleshooting) - Common issues and solutions

## What is waitup?

**waitup** is a powerful **TCP port checker** and **service health monitor** that waits for services to become available. It's the modern replacement for tools like `wait-for-it`, `dockerize`, and `wait-on`.

### Key Features

- ✅ **TCP & HTTP Support**: Check ports and HTTP endpoints with custom headers
- ✅ **Multiple Service Monitoring**: Wait for any or all services simultaneously  
- ✅ **Smart Retry Logic**: Exponential backoff with configurable intervals
- ✅ **Rich Output Options**: JSON, verbose, and quiet modes
- ✅ **Container Optimized**: Alpine Docker images under 10MB
- ✅ **Production Ready**: Built with Rust for speed, safety, and reliability

### Common Use Cases

- **Database Startup**: Wait for PostgreSQL, MySQL, MongoDB in Docker containers
- **Service Dependencies**: Ensure APIs and microservices are ready before starting
- **CI/CD Pipelines**: Check that test services are available before running tests
- **Kubernetes Init Containers**: Wait for external dependencies in pods
- **Health Monitoring**: Monitor HTTP endpoints with custom headers and status codes

## Quick Example

```bash
# Wait for a database before starting your app
waitup postgres:5432 --timeout 60s -- npm start

# Check multiple services with HTTP health endpoints
waitup db:5432 redis:6379 https://api/health --all --timeout 2m

# Use in Docker Compose
docker-compose run app waitup postgres:5432 -- ./start-app.sh
```

## Language and Library Support

**waitup** is available as:

- **CLI Tool**: Cross-platform binary for command-line usage
- **Rust Library**: Type-safe API for Rust applications
- **Docker Images**: Ready-to-use containers for orchestration

## Why Choose waitup?

| Feature | waitup | dockerize | wait-on | wait-for-it |
|---------|--------|-----------|---------|-------------|
| **Language** | Rust 🦀 | Go | Node.js | Bash |
| **HTTP Support** | ✅ Full | ✅ Basic | ✅ Basic | ❌ None |
| **Custom Headers** | ✅ Yes | ❌ No | ❌ No | ❌ No |
| **JSON Output** | ✅ Yes | ❌ No | ❌ No | ❌ No |
| **Multiple Targets** | ✅ Any/All | ❌ No | ✅ Basic | ❌ No |
| **Binary Size** | ~6MB | ~8MB | N/A | N/A |
| **Shell Completions** | ✅ Yes | ❌ No | ❌ No | ❌ No |

## Community and Support

- **Repository**: [grok-rs/waitup](https://github.com/grok-rs/waitup)
- **Documentation**: [docs.rs/waitup](https://docs.rs/waitup)
- **Issues**: [Report bugs or request features](https://github.com/grok-rs/waitup/issues)
- **Discussions**: [GitHub Discussions](https://github.com/grok-rs/waitup/discussions)

## Contributing

waitup is open source and welcomes contributions! Check our [Contributing Guide](https://github.com/grok-rs/waitup/blob/main/CONTRIBUTING.md) to get started.

---

**Ready to get started?** Head to the [Installation Guide](Installation) or jump straight to [Examples](Examples) to see waitup in action!
