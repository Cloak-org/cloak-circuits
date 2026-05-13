# Cloak Circuits 🧬

The Zero-Knowledge circuits and cryptographic proving system for the Cloak protocol.

## Overview

`cloak-circuits` houses the logic that allows users to prove the validity of their transactions without revealing sensitive data. By using ZK-SNARKs, Cloak can verify that a user has sufficient funds and a valid commitment in the shielded pool without exposing their identity or balance.

This repository handles the circuit definitions, constraint logic, and the generation of verification keys used by the smart contracts.

## Key Circuits

- **`withdraw.circom`**: Proves knowledge of a secret (nullifier + randomness) belonging to a leaf in the Merkle Tree.
- **`batch_payroll.circom`**: Enables multi-recipient proofs for confidential business payments.
- **`membership.circom`**: Proves that an address belongs to a specific group or has a certain balance threshold without revealing the exact address.

## Tech Stack

- **Language:** Circom / SnarkJS
- **Proof System:** Groth16 (compact, fast verification)
- **Hashing:** Poseidon (optimized for ZK)
- **Curve:** BN254

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v16+)
- [Circom 2.0](https://docs.circom.io/getting-started/installation/)
- [SnarkJS](https://github.com/iden3/snarkjs)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/[YOUR-ORG]/cloak-circuits.git
   cd cloak-circuits
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Compile the circuits:
   ```bash
   ./scripts/compile.sh
   ```

## Development Workflow

1. **Circuit Design:** Modify `.circom` files in the `circuits/` directory.
2. **Testing:** Run the test suite to ensure constraints are met correctly.
3. **Key Generation:** Use the provided scripts to generate proving and verification keys for new circuit versions.

## Security & Privacy

This project involves critical cryptographic logic. We follow strict development practices and encourage community review. If you find a vulnerability, please report it via our security policy.

## Contributing

We are looking for ZK researchers and developers to help optimize our circuits and improve proof generation times.

1. Pick an issue or propose a change.
2. Ensure your circuits are well-commented and include test cases.
3. Submit a PR for review.

## License

Distributed under the MIT License. See `LICENSE` for more information.

---

*Part of the Cloak Privacy Suite.*
