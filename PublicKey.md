# PublicKey

``` swift
public protocol PublicKey: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### address

``` swift
var address: Address
```

### data

``` swift
var data: Data
```

### verify(message:​signature:​)

``` swift
func verify(message: Data, signature: Data) -> Bool
```

### equals(publicKey:​)

``` swift
func equals(publicKey: PublicKey) -> Bool
```
