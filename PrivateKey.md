# PrivateKey

``` swift
public protocol PrivateKey: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### data

``` swift
var data: Data
```

### publicKey

``` swift
var publicKey: PublicKey
```

### sign(message:​)

``` swift
func sign(message: Data) throws -> Data
```

### equals(privateKey:​)

``` swift
func equals(privateKey: PrivateKey) -> Bool
```
