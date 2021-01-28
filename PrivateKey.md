# PrivateKey

``` swift
public class PrivateKey: Codable, Equatable
```

## Inheritance

`Codable`, `Equatable`

## Properties

### `publicKey`

``` swift
var publicKey: PublicKey
```

## Methods

### `sign(message:)`

``` swift
public func sign(message: Data) throws -> Data
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: PrivateKey, rhs: PrivateKey) -> Bool
```
