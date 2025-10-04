# Copilot Instructions for Tailscale

This codebase implements Tailscale, a WireGuard-based VPN service. Here's what you need to know to be productive.

## Architecture Overview

Tailscale consists of these key components:
- **`cmd/tailscaled/`** - The main daemon that runs on each device
- **`cmd/tailscale/`** - CLI tool for controlling the daemon
- **`control/controlclient/`** - Client for communicating with Tailscale's control plane
- **`wgengine/`** - WireGuard engine abstraction and packet routing
- **`derp/`** - Relay servers for NAT traversal when direct connections fail
- **`ipn/`** - Inter-Process Networking layer between CLI and daemon
- **`tailcfg/`** - Configuration types shared between client and control plane

The daemon (`tailscaled`) is the core - it manages WireGuard connections, handles authentication with the control plane, and routes packets. The CLI (`tailscale`) is just a thin client that talks to the daemon via a local API.

## Build System

- **Use `./tool/go`** instead of system `go` - this ensures you're using Tailscale's pinned Go toolchain from their fork
- **For distribution builds**: Use `./build_dist.sh` to embed version info and git commit hashes
- **Quick dev builds**: `./tool/go install tailscale.com/cmd/tailscale{,d}` builds both binaries
- **Dependency management**: Run `make updatedeps` to update and verify dependency constraints with `depaware`

## Testing Patterns

- Standard Go testing with `func Test*` - use `./tool/go test` 
- Many tests use `tstest` package for Tailscale-specific test utilities
- Integration tests often mock the control plane using `testcontrol`
- Use `make vet lint` for code quality checks

## Development Workflow

1. **Build with custom Go**: Always use `./tool/go` for consistency with CI/production
2. **Dependency checks**: `make depaware` validates dependency constraints - Tailscale is strict about what each binary can import
3. **Version embedding**: Use `build_dist.sh` when testing with actual version info needed
4. **Platform considerations**: Code has extensive platform-specific builds (`_linux.go`, `_windows.go`, etc.)

## Code Conventions

- **Package naming**: Follows Go's `package/subpackage` pattern, e.g., `tailscale.com/wgengine/magicsock`
- **Commit messages**: Use Go-style format: `package: short description` with optional longer body (see `docs/commit-messages.md`)
- **Platform variants**: Many files have platform suffixes for OS-specific implementations
- **Build tags**: Features controlled by build tags - see `cmd/featuretags/` for tag management

## Key Integration Points

- **Control plane communication**: All auth/config happens through `control/controlclient`
- **Packet flow**: `wgengine` → `magicsock` → WireGuard or DERP relays
- **Local API**: `ipn/ipnlocal` provides the daemon's HTTP API that CLI uses
- **Cross-platform abstractions**: `router/` for route management, `tun/` for network interfaces

## Common Tasks

- **Adding CLI commands**: Extend `cmd/tailscale/cli/` with new subcommands
- **Daemon features**: Modify `ipn/ipnlocal` for new daemon functionality  
- **Network changes**: WireGuard/routing logic lives in `wgengine/`
- **Control plane**: Protocol changes require updates to `tailcfg/` types

When making changes, consider platform compatibility and dependency constraints - this codebase runs on many platforms with strict size/dependency requirements for some builds (see `depaware-min*.txt` files).