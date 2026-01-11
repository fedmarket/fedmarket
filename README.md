# FedMarket: Decentralized Federated Learning Marketplace

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Decentralized Marketplace for Federated Learning on the NOSTR Protocol**

**Status:** Proof-of-concept implementation with production deployment capabilities. Tested on public and private NOSTR relays.

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [Usage Examples](#usage-examples)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Development](#development)
- [License](#license)

---

## Overview

FedMarket is a proof-of-concept implementation of a **decentralized federated learning marketplace** built on the [NOSTR protocol](https://github.com/nostr-protocol/nostr). 

Unlike traditional federated learning systems that rely on centralized coordinators, FedMarket enables:


-  **True decentralization** - Communication over public NOSTR relays
-  **Payment integration** - Built-in Lightning Network payment protocol (NIP-57)
-  **Privacy-preserving** - Encrypted coordination and message exchange 
-  **Validation** - Algorithmic detection of malicious or lazy service providers
-  **Cryptographic integrity verification** - SHA-256 hash verification ensures models cannot be tampered

### Why FedMarket?

**Problem:** Traditional federated learning requires trusted centralized coordinators, creating single points of failure and vendor lock-in.

**Solution:** FedMarket uses NOSTR's decentralized relay network for coordination, enabling:
- No single point of failure
- Censorship resistance
- Economic incentives via Bitcoin/Lightning
- Open protocol anyone can build on
---

## Key Features

### Protocol Implementation
- ✅ **NIP-90 Data Vending Machines** - Job request/result protocol
- ✅ **Custom Event Kinds** - Kind 8000 (JobRequest), 6000 (JobResult), 7000 (JobFeedback)
- ✅ **Multi-relay communication** - Redundant relay connections for reliability
- ✅ **Event deduplication** - Automatic handling of duplicate events across relays

### Cryptographic Security
- ✅ **SHA-256 model integrity** - Every model exchange is hash-verified
- ✅ **Schnorr signatures** - All events cryptographically signed
- ✅ **Zero tampering** - Through hash verification  

### Federated Learning
- ✅ **FedAvg algorithm** - Classical federated averaging
- ✅ **Validation mechanisms** - Detect malicious/lazy service providers (with simplified rules)
- ✅ **Multi-round training** - Support for iterative model improvement
- ✅ **Data splitting** - Automatic dataset partitioning across DVMs

### Storage Options
- ✅ **Local storage** - File-based model storage (default)
- ✅ **HTTP server support** - Remote model storage
- 🔄 **Cloud storage** - Blossom/IPFS integration (planned)

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    NOSTR Relays (Public)                     │
│              relay.damus.io, nos.lol, etc.                   │
└─────────────────────────────────────────────────────────────┘
                          ↑     ↓
                    WebSocket Events
                          ↑     ↓
        ┌─────────────────┴─────┴──────────────────┐
        │                                          │
   ┌────▼────┐                               ┌─────▼─────┐
   │ Customer│                               │    DVM    │
   │(Aggregator)                             │ (Service  │
   │         │                               │ Provider) │
   └────┬────┘                               └─────┬─────┘
        │                                          │
        │ 1. JobRequest (Kind 8000)                │
        │ ────────────────────────────────────────>│
        │                                          │
        │ 2. JobFeedback (Kind 7000)               │
        │ <────────────────────────────────────────│
        │                                          │
        │                                  ┌───────▼────────┐
        │                                  │ Train on data  │
        │                                  │ Hash: SHA-256  │
        │                                  └───────┬────────┘
        │                                          │
        │ 3. JobResult (Kind 6000) + Hash          │
        │ <────────────────────────────────────────│
        │                                          │
   ┌────▼────────┐                                 │
   │Verify Hash  │                                 │
   │Validate     │                                 │
   │FedAvg       │                                 │
   └────┬────────┘                                 │
        │                                          │
        │ 4. Payment (NIP-57)                      │
        │ ────────────────────────────────────────>│
        │                                          │
```

---

## Quick Start

### Prerequisites

- **Rust** 1.70+ ([Install Rust](https://rustup.rs/))
- **Python** 3.8+ with PyTorch
- **Conda** (recommended) or virtualenv

### Complete Installation Guide

#### Step 1: Install Rust
```bash
# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Verify installation
rustc --version
cargo --version
```

#### Step 2: Install Conda
```bash
# Download Miniconda (if not already installed)
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh

# For macOS:
# wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh
# bash Miniconda3-latest-MacOSX-x86_64.sh

# Follow prompts, then reload shell
source ~/.bashrc  # or source ~/.zshrc for macOS
```

#### Step 3: Clone Repository
```bash
git clone https://github.com/fedmarket/fedmarket.git
cd fedmarket
```

#### Step 4: Setup Python Environment
```bash
# Create conda environment with Python 3.9
conda create -n fedmarket python=3.9 -y
conda activate fedmarket

# Install PyTorch and dependencies
conda install pytorch torchvision -c pytorch -y

# Verify PyTorch installation
python -c "import torch; print(f'PyTorch {torch.__version__} installed')"
```

### Step 5: Set Environment Variables

```bash
# Set CONDA_PREFIX
export CONDA_PREFIX=$HOME/miniconda3/envs/fedmarket

# Platform-specific library path
# Linux:
export LD_LIBRARY_PATH="$CONDA_PREFIX/lib:$LD_LIBRARY_PATH"

# macOS:
export DYLD_FALLBACK_LIBRARY_PATH="$CONDA_PREFIX/lib:$DYLD_FALLBACK_LIBRARY_PATH"

# Add to your shell config for persistence
echo "export CONDA_PREFIX=$HOME/miniconda3/envs/fedmarket" >> ~/.bashrc
echo 'export LD_LIBRARY_PATH="$CONDA_PREFIX/lib:$LD_LIBRARY_PATH"' >> ~/.bashrc  # Linux
# or for macOS: echo 'export DYLD_FALLBACK_LIBRARY_PATH="$CONDA_PREFIX/lib:$DYLD_FALLBACK_LIBRARY_PATH"' >> ~/.zshrc
```

#### Step 6: Build the Project
```bash
# Build in release mode
cargo build --release

# This will:
# ✓ Compile Rust code
# ✓ Link PyO3 bindings to your conda Python
# ✓ Create binaries in target/release/
```


#### Step 7: Verify Installation
```bash
# Make sure conda environment is active
conda activate fedmarket

# Run tests
cargo test

# Expected output:
# running 15 tests
# test ml::validation::tests::... ok
# test protocol::job_request::tests::... ok
# ...
# test result: ok. 15 passed; 0 failed
```

#### Troubleshooting

**Issue: PyO3 linking errors**
```bash
# Ensure CONDA_PREFIX is set correctly
echo $CONDA_PREFIX
# Should output: /path/to/miniconda3/envs/fedmarket

# If empty, set it:
export CONDA_PREFIX=$(conda info --base)/envs/fedmarket

# Clean and rebuild
cargo clean
cargo build --release
```

**Issue: Python not found**
```bash
# Verify conda environment
conda activate fedmarket
which python
# Should output: /path/to/miniconda3/envs/fedmarket/bin/python

# Verify PyTorch
python -c "import torch; print(torch.__version__)"
```

### Adding Relay URLs

To use your own NOSTR relay or add backup relays, modify the `--relays` argument when running the binaries, or edit the default values in the code:

**In `customer.rs` and `dvm.rs`**:
```rust
#[arg(long, default_values_t = vec![
    "wss://relay.damus.io".to_string(),
    "wss://nos.lol".to_string(),
])]
relays: Vec<String>,
```

The system will publish and subscribe to all listed relays for redundancy. 


### Run A Federated Learning Session (localhost)

Local storage for the model checkpoints only, coordination still runs on relays

**Terminal 0 - File Server**

```bash
python python/file_server.py --port 8000
```

**Terminal 1 - Start DVM 0**

```bash
./target/release/dvm --id 0 --storage http://localhost:8000
```

**Terminal 2 - Start DVM 1**

```bash
./target/release/dvm --id 1 --storage http://localhost:8000
```

**Terminal 3 - Run Customer (Coordinator)**

```bash
./target/release/customer \
  --num-dvms 2 \
  --rounds 3 \
  --storage http://localhost:8000 \
  --dvms npub1wx386...,npub1ll2xc...
```

**Expected Output:**
```
✓ Connected to relays
✓ Hash verified - Model integrity confirmed! 
✓ Validation passed 
```

### Alternative: Local Filesystem Storage (No HTTP Server)

For simplest testing without file server:

**Terminal 1 - Start DVM 0:**
```bash
./target/release/dvm --id 0
```

**Terminal 2 - Start DVM 1:**
```bash
./target/release/dvm --id 1
```

**Terminal 3 - Run Customer (Coordinator):**
```bash
./target/release/customer \
  --num-dvms 2 \
  --rounds 3 \
  --dvms npub1wx386...,npub1ll2xc...
```

### Run with Remote HTTP Storage (Production)

For production deployments with remote model storage and authentication:

#### Set Environment Variables

```bash
# Storage server URL
export FEDMARKET_STORAGE_URL="https://your-server.com"

# Authentication token (if your server requires it)
export FEDMARKET_AUTH_TOKEN="your-secret-token"

# Optional: Add to ~/.bashrc for persistence
echo 'export FEDMARKET_STORAGE_URL="https://your-server.com"' >> ~/.bashrc
echo 'export FEDMARKET_AUTH_TOKEN="your-secret-token"' >> ~/.bashrc
source ~/.bashrc
```

#### Start Customer with HTTP Storage
```bash
# Make sure environment variables are set
export FEDMARKET_AUTH_TOKEN="your-secret-token"

./target/release/customer \
  --num-dvms 3 \
  --rounds 5 \
  --storage https://your-server.com \
  --dvms npub1...,npub2...,npub3...
```

#### Start DVMs with HTTP Storage
```bash
# Terminal 1 - DVM 0
export FEDMARKET_AUTH_TOKEN="your-secret-token"
./target/release/dvm --id 0 --storage https://your-server.com

# Terminal 2 - DVM 1
export FEDMARKET_AUTH_TOKEN="your-secret-token"
./target/release/dvm --id 1 --storage https://your-server.com

# Terminal 3 - DVM 2
export FEDMARKET_AUTH_TOKEN="your-secret-token"
./target/release/dvm --id 2 --storage https://your-server.com
```

**Expected Output:**
```
🔐 Using authentication token for HTTP uploads
📁 Using HTTP storage: https://your-server.com
✓ Connected to relays
📤 Uploading to HTTP server: https://your-server.com
  ✓ Uploaded to: https://your-server.com/model_abc123.bin
  📊 Size: 12.34 KB
✓ Hash verified - Model integrity confirmed! 
✓ Validation passed 
```

**Security Notes:**
- Authentication token is required for model uploads (PUT requests)
- Model downloads are public (GET requests)
- All uploads are verified with SHA-256 hash
- Keep your `FEDMARKET_AUTH_TOKEN` secure and never commit it to version control

---

## How It Works

### 1. Protocol Flow

```
Customer                    Relay                     DVM
   │                          │                        │
   │─────JobRequest(8000)────>│                        │
   │                          │────JobRequest────────>│
   │                          │                        │
   │                          │<───JobFeedback(7000)──│
   │<────JobFeedback─────────│                        │
   │                          │                        │
   │                          │                    [Training]
   │                          │                        │
   │                          │<───JobResult(6000)────│
   │<────JobResult───────────│      + SHA256          │
   │                          │                        │
   [Verify Hash]              │                        │
   [Validate]                 │                        │
   [Aggregate]                │                        │
   │                          │                        │
   │─────Payment(9735)───────>│                        │
   │                          │────Payment────────────>│
```

### 2. Event Types

**JobRequest (Kind 8000)**
- Customer publishes training job specification
- Includes: dataset info, model params, relay list
- Tagged with selected DVM public keys

**JobFeedback (Kind 7000)**
- DVM acknowledges job receipt
- Status updates: `payment_required`, `processing`, `success`
- Optional: partial results during training

**JobResult (Kind 6000)**
- DVM returns trained model parameters
- Includes: model URL, SHA-256 hash, training metrics
- Customer verifies hash before accepting

**Payment (Kind 9735)**
- Lightning Network payment receipt (NIP-57)
- Currently: dummy implementation for PoC

### 3. Validation

FedMarket implements multiple validation checks:

**Hash Verification**
```rust
// Every model exchange is cryptographically verified
let computed_hash = sha256(model_bytes);
assert_eq!(computed_hash, dvm_reported_hash);
```

**Training Progress Validation**
```rust
// Detect lazy DVMs (simplified in PoC)
if current_loss >= previous_loss {
    // DVM may be lazy or malicious
    reassign_job();
}
```

---

## Project Structure

```
fedmarket/
├── src/
│   ├── main.rs              # Entry point
│   ├── customer.rs          # Customer/aggregator implementation
│   ├── dvm.rs               # DVM/service provider implementation
│   ├── protocol/            # NOSTR protocol handling
│   │   ├── events.rs        # Event types (8000, 6000, 7000)
│   │   ├── relay.rs         # Relay communication
│   │   └── keys.rs          # Cryptographic keys
│   ├── ml/                  # Machine learning
│   │   ├── fedavg.rs        # FedAvg algorithm
│   │   ├── validation.rs    # DVM validation logic
│   │   └── models.rs        # PyTorch model wrappers
│   ├── storage/             # Model storage backends
│   │   ├── local.rs         # Local filesystem
│   │   ├── http.rs          # HTTP server
│   │   └── traits.rs        # Storage trait
│   └── utils/               # Utilities
│       ├── hash.rs          # SHA-256 verification
│       └── serialization.rs # Model serialization
├── python/                  # Python ML code (called via PyO3)
│   ├── models/
│   │   └── mnist.py         # MNIST model definition
│   └── training/
│       └── trainer.py       # Training loop
├── Cargo.toml               # Rust dependencies
├── README.md                # This file
└── LICENSE                  # MIT License
```

---

## Configuration

### Command Line Options

#### Customer (Aggregator)

```bash
./target/release/customer --help

Options:
  --num-dvms <N>              Number of DVMs [default: 3]
  --rounds <N>                Training rounds [default: 5]
  --dvms <NPUBS>              Comma-separated DVM public keys (npub format)
  --storage <BACKEND>         Storage backend: local | http://... [default: local]
  --relays <URLS>             Comma-separated relay URLs
  --epochs <N>                Epochs per round [default: 1]
  --batch-size <N>            Batch size [default: 32]
```

#### DVM (Service Provider)

```bash
./target/release/dvm --help

Options:
  --id <N>                    DVM identifier [default: 0]
  --storage <BACKEND>         Storage backend: local | http://... | blossom [default: local]
  --relays <URLS>             Comma-separated relay URLs
  --keypair-file <PATH>       Path to saved keypair (for persistent identity)
```

---

## Development

### Build from Source

```bash
# Debug build
cargo build

# Release build (optimized)
cargo build --release

# Run tests
cargo test

# Run with logging
RUST_LOG=debug ./target/release/customer ...
```

### Python Development

```bash
# Activate conda environment
conda activate fedmarket

# Install development dependencies
pip install pytest black flake8

# Run Python tests
pytest python/tests/

# Format code
black python/
```

### Code Style

```bash
# Format Rust code
cargo fmt

# Lint Rust code
cargo clippy

# Format Python code
black python/
```

---

## Security

### Cryptographic Guarantees

✅ **Model Integrity:** SHA-256 hash verification prevents tampering  
✅ **Event Authenticity:** Schnorr signatures verify event origin  
✅ **Relay Independence:** Multiple relays prevent single point of failure  
✅ **No Trusted Parties:** Fully decentralized architecture

### Validation Mechanisms

✅ **Validation Algorithm:** Detects lazy/malicious DVMs  
✅ **Loss Monitoring:** Validates training progress  
✅ **Peer Comparison:** Cross-validates DVM outputs  
✅ **Timeout Protection:** Prevents DoS by slow DVMs

### Known Limitations

⚠️ **Sybil Attacks:** No reputation system (future work)  
⚠️ **Data Poisoning:** No defense against malicious training data  
⚠️ **Payments:** Dummy implementation in current PoC


### Validation and Lazy DVM Detection

**Current Implementation (PoC):**
The validation of non-lazy DVMs in this proof-of-concept is simplified and relies on the computational results reported by the DVMs themselves (training metrics like loss and accuracy). The `validation.rs` module performs basic checks:
- Verifies loss improvement over previous rounds
- Compares performance against peer DVMs
- Checks minimum accuracy thresholds

**Limitation:**
This approach assumes DVMs honestly report their training metrics. A malicious DVM could:
- Report fake metrics without actually training
- Return a slightly modified previous model
- Claim training completion while doing minimal work

**Production Recommendation:**
For robust detection of lazy or malicious DVMs, the customer (aggregator) should:

1. **Independent Validation Set:** Maintain a private validation dataset

2. **Cross-Validation:** Run inference on received models before aggregation

3. **Statistical Tests:** Compare model parameter distributions

4. **Challenge-Response:** Occasionally request proof of computation (Ask DVM to provide intermediate gradients or activations)

**Future Work:**
- Reputation system based on validation history
- Economic penalties for lazy/malicious behavior

---

## Troubleshooting

### Common Issues

**Issue:** `Error connecting to relay`
```bash
# Solution: Check relay status
curl -I https://relay.damus.io

# Try different relays
./target/release/dvm --relays wss://nos.lol
```

**Issue:** `Hash verification failed`
```bash
# This should never happen! Indicates:
# - Relay tampering (very unlikely)
# - Storage corruption
# - Network transmission error

# Check logs:
RUST_LOG=debug ./target/release/customer ...
```

**Issue:** `PyTorch import error`
```bash
# Ensure conda environment is activated
conda activate fedmarket

# Reinstall PyTorch
pip install torch torchvision --force-reinstall
```

**Issue:** `DVM not receiving JobRequests`
```bash
# Check DVM public key matches customer command
./target/release/dvm --id 0  # Prints: "Pubkey (npub): npub1wx3863..."

# Use this exact npub in customer command:
./target/release/customer --dvms npub1wx3863...
```
**Issue:** `MNIST download fails`
```bash
# Manual download (if needed)
mkdir -p data/MNIST/raw
cd data/MNIST/raw
wget http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz
wget http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz
cd ../../..
```
---

## Documentation

- **NOSTR Protocol:** [github.com/nostr-protocol/nostr](https://github.com/nostr-protocol/nostr)
- **NIP-90 (Data Vending Machines):** [NIP-90 Spec](https://github.com/nostr-protocol/nips/blob/master/90.md)
- **NIP-57 (Lightning Payments):** [NIP-57 Spec](https://github.com/nostr-protocol/nips/blob/master/57.md)
- **FedAvg Paper:** [McMahan et al., 2017](https://arxiv.org/abs/1602.05629)

---

## Future Work

- ⚡ **Payments:** Full Lightning Network integration
- 🌐 **Storage:** Blossom/IPFS integration
- 📱 **UX:** Web/mobile client development
- 📊 **ML:** Support for more algorithms (DiLoCo, SecAgg, etc.)

### Custom Dataset

```bash
./target/release/customer \
  --num-dvms 3 \
  --rounds 5 \
  --dataset fashion-mnist \
  --dvms npub1...,npub2...,npub3...
```

### Custom Model Storage

```bash
# Local path
./target/release/dvm --id 0 --storage /my/custom/path

# HTTP server
./target/release/dvm --id 0 --storage http://my-server:8081

# Blossom (future)
./target/release/dvm --id 0 --storage blossom
```

### Custom Relays

```bash
./target/release/dvm --id 0 \
  --relays wss://relay.damus.io,wss://nos.lol,wss://relay.nostr.band
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- NOSTR protocol developers
- Rust community
- Bitcoin & Lightning Network developers

---

**Note on Anonymization:** This repository contains anonymized documentation for double-blind peer review. Internal code references may use different naming conventions. The permanent, de-anonymized repository will be made available upon paper acceptance.