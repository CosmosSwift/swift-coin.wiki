# Coin

``` swift
public struct Coin: Codable
```

## Inheritance

`Codable`, `Comparable`, `ExpressibleByArgument`

## Initializers

### `init?(argument:)`

``` swift
public init?(argument: String)
```

### `init(denomination:amount:)`

``` swift
public init(denomination: String, amount: UInt)
```

### `init?(string:)`

``` swift
public init?(string: String)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `+(lhs:rhs:)`

``` swift
public static func +(lhs: Coin, rhs: Coin) -> Coin
```

### `<(lhs:rhs:)`

``` swift
public static func <(lhs: Coin, rhs: Coin) -> Bool
```
