# HexadecimalData

``` swift
public struct HexadecimalData: RawRepresentable, Codable
```

## Inheritance

`Codable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: Data)
```

### `init(_:)`

``` swift
public init(_ data: Data)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `rawValue`

``` swift
var rawValue: Data
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
