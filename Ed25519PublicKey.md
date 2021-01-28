# Ed25519PublicKey

``` swift
public class Ed25519PublicKey: PublicKey
```

## Inheritance

[`PublicKey`](./PublicKey)

## Initializers

### `init(from:)`

``` swift
public required convenience init(from decoder: Decoder) throws
```

## Properties

### `address`

``` swift
var address: Address
```

## Methods

### `encode(to:)`

``` swift
public override func encode(to encoder: Encoder) throws
```

### `verify(message:signature:)`

``` swift
override public func verify(message: Data, signature: Data) -> Bool
```
