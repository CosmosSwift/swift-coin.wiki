# Coins

``` swift
public struct Coins: Codable
```

## Inheritance

`Codable`, `Equatable`

## Initializers

### `init(coins:)`

``` swift
public init(coins: [Coin] = [])
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Properties

### `coins`

``` swift
let coins: [Coin]
```

### `isAllPositive`

``` swift
var isAllPositive: Bool
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: Coins, rhs: Coins) -> Bool
```

### `isAllGreaterThan(coins:)`

``` swift
public func isAllGreaterThan(coins: Coins) -> Bool
```
