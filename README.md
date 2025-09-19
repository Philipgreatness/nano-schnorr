# Nano-Schnorr: Compact Digital Signatures

A lightweight, efficient Schnorr signature implementation for secure blockchain cryptography, providing compact and verifiable digital signatures with minimal computational overhead.

## Overview

Nano-Schnorr delivers a high-performance digital signature scheme with the following key features:

- Compact signature representation
- Efficient cryptographic verification
- Minimal computational requirements
- Enhanced security compared to traditional signature algorithms
- Native blockchain signature validation

The project implements the Schnorr signature protocol, enabling secure, lightweight digital signatures for blockchain and decentralized applications.

## Architecture

The system is built around a core Schnorr signature verification mechanism:

```mermaid
graph TD
    A[Message] --> B[Signature Generation]
    A --> C[Signature Verification]
    
    B --> D[Private Key]
    B --> E[Nonce]
    
    C --> F[Public Key]
    C --> G[Signature]
    
    D --> H[Cryptographic Proof]
    E --> H
    F --> H
    G --> H
    
    H --> I[Signature Validation]
```

Core components:
- Signature generation primitive
- Signature verification mechanism
- Nonce management for replay prevention
- Cryptographic key validation
- Deterministic signature creation

## Contract Documentation

### schnorr-signature.clar

The core contract implementing Schnorr signature generation and verification.

#### Key Features:

1. **Signature Generation**
   - Create compact digital signatures
   - Support for deterministic nonce generation
   - Cryptographically secure signature creation

2. **Signature Verification**
   - Efficient signature validation
   - Nonce replay protection
   - Public key authentication

3. **Cryptographic Primitives**
   - Message signing
   - Signature verification
   - Key management helpers

## Getting Started

### Prerequisites
- Clarinet
- Stacks wallet

### Installation

1. Clone the repository
2. Install dependencies:
```bash
clarinet install
```

3. Test the contract:
```bash
clarinet test
```

### Basic Usage

1. Register a user:
```clarity
(contract-call? .health-mesh register-user (some "John") (some "profile-url"))
```

2. Register a device:
```clarity
(contract-call? .health-mesh register-device "device-123" "smartwatch")
```

3. Grant data access:
```clarity
(contract-call? .health-mesh grant-data-permission 
  GRANTEE_PRINCIPAL 
  "heart-rate" 
  u86400 
  "research-study")
```

## Function Reference

### User Management

```clarity
(register-user (name (optional (string-utf8 50))) (profile-data-url (optional (string-utf8 256))))
(update-profile (name (optional (string-utf8 50))) (profile-data-url (optional (string-utf8 256))))
(deactivate-account)
```

### Device Management

```clarity
(register-device (device-id (string-utf8 64)) (device-type (string-utf8 50)))
(update-device-sync (device-id (string-utf8 64)))
(remove-device (device-id (string-utf8 64)))
```

### Data Access Control

```clarity
(grant-data-permission (grantee-id principal) (data-type (string-utf8 30)) (duration uint) (purpose (string-utf8 100)))
(revoke-data-permission (grantee-id principal) (data-type (string-utf8 30)))
(record-data-access (user-id principal) (data-type (string-utf8 30)))
```

### Community Features

```clarity
(create-health-challenge (name (string-utf8 100)) (description (string-utf8 256)) ...)
(join-challenge (challenge-id uint))
(submit-challenge-completion (challenge-id uint))
(claim-challenge-reward (challenge-id uint))
```

## Development

### Testing

Run the test suite:
```bash
clarinet test
```

### Local Development

1. Start Clarinet console:
```bash
clarinet console
```

2. Deploy contract:
```bash
clarinet deploy
```

## Security Considerations

1. **Data Privacy**
   - All actual health data is stored off-chain
   - Only encrypted storage references are maintained on-chain
   - Granular permission control with expiration

2. **Access Control**
   - Time-bound permissions
   - Revocable access rights
   - Transparent consent tracking

3. **Limitations**
   - Contract cannot guarantee off-chain data deletion
   - Users should review permissions regularly
   - Research contributions are one-way and cannot be withdrawn