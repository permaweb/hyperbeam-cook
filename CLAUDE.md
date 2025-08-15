# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

HyperBEAM is an Erlang-based (BEAM) client implementation of the AO-Core protocol for decentralized computations. It serves as the node software for the decentralized operating system that AO enables.

## Development Commands

### Build and Compile
```bash
# Compile the project
rebar3 compile

# Compile with specific profiles
rebar3 as rocksdb compile
rebar3 as genesis_wasm compile
rebar3 as rocksdb,genesis_wasm compile

# Clean build artifacts
rebar3 clean
```

### Running HyperBEAM
```bash
# Start development shell with default configuration
rebar3 shell

# Start with specific profiles
rebar3 as rocksdb shell
rebar3 as rocksdb,genesis_wasm shell

# Start with debugger
rebar3 debugger
```

### Testing
```bash
# Run all tests with verbose output and 10x scale timeouts
rebar3 eunit

# Run specific test module
rebar3 eunit --module dev_test
rebar3 eunit --module dev_lua_test

# Run Lua tests specifically
rebar3 lua-test
```

### Release Management
```bash
# Create a production release
rebar3 release

# Create release with profiles
rebar3 as rocksdb,genesis_wasm release
```

### Documentation
```bash
# Generate Erlang documentation
rebar3 edoc

# Build and serve documentation site
pip3 install mkdocs mkdocs-material mkdocs-git-revision-date-localized-plugin
./docs/build-all.sh
cd mkdocs-site && python3 -m http.server 8000
```

### Verification
```bash
# Verify node is running
curl http://localhost:10000/~meta@1.0/info
```

## High-Level Architecture

### Core Components

**Message-Based Architecture**: HyperBEAM treats all data as "messages" - binary terms or function maps that can be executed by devices. Messages beget further messages through function application and composition, creating a combinator-based computational model.

**Device System**: The system is built around "devices" - modular computational units that process messages. Key devices include:
- `~meta@1.0`: Node configuration and hardware management
- `~relay@1.0`: Message relay between nodes and HTTP network
- `~wasm64@1.0`: WebAssembly execution via WAMR
- `~process@1.0`: Persistent shared executions with customizable schedulers
- `scheduler@1.0`: Linear hashpath assignment for deterministic ordering
- `dev_genesis_wasm`: Legacy AO process execution wrapper

**Storage Layer** (`hb_store_*` modules):
- Multiple backend support: LMDB (default), RocksDB (optional), filesystem, LRU cache
- Gateway integration for Arweave network access
- Remote node store for distributed storage

**HTTP Server** (`hb_http_server`):
- Cowboy-based HTTP/1.1, HTTP/2, and optional HTTP/3 support
- RFC-9421 HTTP Message Signatures for authentication
- Device routing through URL paths (e.g., `/~device@version/path`)

**Client Infrastructure** (`hb_client`, `hb_http_client`):
- Connection pooling and supervision
- Support for both HTTP and HTTPS with certificate validation
- Gateway client for Arweave network operations

### Key Architectural Patterns

**Options System** (`hb_opts`): Global and local configuration management with deterministic behavior guarantees. Options can be overridden locally but must never affect deterministic execution results.

**Event System** (`hb_event`): Conditional event tracking and storage for debugging and monitoring (controlled by compile flags).

**Codec Layer** (`dev_codec_*`): Multiple encoding/decoding formats including HTTP signatures, JSON, ANS-104, and custom structured formats.

**Process Management** (`dev_process`, `dev_process_worker`, `dev_process_cache`): Manages persistent computational processes with caching, worker pools, and schedule management.

## Configuration

Configuration is managed through:
1. `config.flat` file in the project root
2. Environment variables (HB_PORT, HB_KEY, HB_CONFIG, etc.)
3. Runtime configuration via HTTP signed messages to `/~meta@1.0/info`

Default configuration is in `hb_opts:default_message/0` with port 10000 and preloaded devices.

## Build Profiles

- `genesis_wasm`: Enables Genesis WebAssembly support for legacy AO processes
- `rocksdb`: Enables RocksDB storage backend
- `http3`: Enables HTTP/3 support via QUIC
- `no_events`: Disables event tracking
- `store_events`: Enables event storage
- `ao_profiling`: Enables AO profiling
- `eflame`: Enables flame graph profiling

## Native Components

The project includes C/Rust NIFs (Native Implemented Functions):
- `hb_beamr`: WASM runtime integration with WAMR
- `hb_keccak`: Keccak hashing
- `dev_snp_nif`: TEE/SNP attestation support
- `elmdb`: LMDB database bindings

WAMR (WebAssembly Micro Runtime) is built via Makefile with Memory64 support and tail calls enabled.