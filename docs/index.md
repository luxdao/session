# SessionVM Documentation

Post-quantum secure messaging VM for the Lux blockchain ecosystem.

## Quick Start

```go
import (
    "lux.network/session/crypto"
    "lux.network/session/vm"
)

// Generate post-quantum identity
identity, err := crypto.GenerateIdentity()

// Encrypt to recipient
ciphertext, err := crypto.EncryptToRecipient(recipientKEMPublicKey, plaintext)

// Sign message
signature, err := crypto.Sign(identity.DSASecretKey, message)
```

## Contents

- [Cryptography](./crypto.md) - Post-quantum cryptographic primitives
- [Architecture](./architecture.md) - System design and components
- [Integration](./integration.md) - Integrating SessionVM into your chain
- [API Reference](https://pkg.go.dev/lux.network/session) - Go package documentation

## Related

- [luxcpp/session](https://github.com/luxcpp/session) - C++ storage server
- [lux.network/crypto](https://github.com/luxdao/crypto) - Cryptographic primitives
- [parsdao/node](https://github.com/parsdao/node) - Pars blockchain integration
