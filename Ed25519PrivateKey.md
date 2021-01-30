# Ed25519PrivateKey

``` swift
public class Ed25519PrivateKey: PrivateKey
```

## Inheritance

[`PrivateKey`](./PrivateKey)

## Initializers

### `init(data:)`

``` swift
public init(data: Data) throws
```

### `init(from:)`

``` swift
public required convenience init(from decoder: Decoder) throws
```

## Properties

### `publicKey`

``` swift
var publicKey: PublicKey
```

## Methods

### `encode(to:)`

``` swift
public override func encode(to encoder: Encoder) throws
```

### `sign(message:)`

``` swift
override public func sign(message: Data) throws -> Data
```
