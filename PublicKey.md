# PublicKey

``` swift
public class PublicKey: Codable, Equatable
```

## Inheritance

`Codable`, `Equatable`

## Properties

### `address`

``` swift
var address: Address
```

## Methods

### `verify(message:signature:)`

``` swift
public func verify(message: Data, signature: Data) -> Bool
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: PublicKey, rhs: PublicKey) -> Bool
```
