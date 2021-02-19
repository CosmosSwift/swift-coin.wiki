# Account

``` swift
public struct Account
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`ProtocolCodable`](./ProtocolCodable)

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```

## Requirements

### address

``` swift
var address: AccountAddress
```

### set(address:​)

``` swift
mutating func set(address: AccountAddress) throws
```

### publicKey

``` swift
var publicKey: PublicKey?
```

### set(publicKey:​)

``` swift
mutating func set(publicKey: PublicKey) throws
```

### accountNumber

``` swift
var accountNumber: UInt64
```

### set(accountNumber:​)

``` swift
mutating func set(accountNumber: UInt64) throws
```

### sequence

``` swift
var sequence: UInt64
```

### set(sequence:​)

``` swift
mutating func set(sequence: UInt64) throws
```

### coins

``` swift
var coins: [Coin]
```

### set(coins:​)

``` swift
mutating func set(coins: [Coin]) throws
```

### spendableCoins(blockTime:​)

``` swift
func spendableCoins(blockTime: TimeInterval) -> [Coin]
```
