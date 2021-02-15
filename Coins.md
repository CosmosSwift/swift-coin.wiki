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

### `count`

``` swift
var count: Int
```

### `isEmpty`

``` swift
var isEmpty: Bool
```

### `isAllPositive`

``` swift
var isAllPositive: Bool
```

### `isValid`

``` swift
var isValid: Bool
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

### `marshalJSON()`

``` swift
public func marshalJSON() throws -> Data
```

### `isAllGreaterThan(coins:)`

``` swift
public func isAllGreaterThan(coins: Coins) -> Bool
```

### `+(lhs:rhs:)`

``` swift
public static func +(lhs: Coins, rhs: Coins) -> Coins
```

### `amountOf(denomination:)`

``` swift
public func amountOf(denomination: String) -> UInt
```

### `validate(denomination:)`

``` swift
public static func validate(denomination: String) throws
```
