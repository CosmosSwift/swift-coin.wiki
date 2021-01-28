# Account

``` swift
public protocol Account: ProtocolCodable, CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`, [`ProtocolCodable`](./ProtocolCodable)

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
var coins: Coins
```

### set(coins:​)

``` swift
mutating func set(coins: Coins) throws
```

### spendableCoins(blockTime:​)

``` swift
func spendableCoins(blockTime: TimeInterval) -> Coins
```
