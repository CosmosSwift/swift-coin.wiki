# SendKeeper

``` swift
public protocol SendKeeper: ViewKeeper
```

## Inheritance

[`ViewKeeper`](./ViewKeeper)

## Requirements

### inputOutputCoins(request:​inputs:​outputs:​)

``` swift
func inputOutputCoins(request: Request, inputs: [Input], outputs: [Output]) throws
```

### sendCoins(request:​fromAddress:​toAddress:​amount:​)

``` swift
func sendCoins(request: Request, fromAddress: AccountAddress, toAddress: AccountAddress, amount: [Coin]) throws
```

### subtractCoins(requet:​address:​amount:​)

``` swift
@discardableResult func subtractCoins(requet: Request, address: AccountAddress, amount: [Coin]) throws -> [Coin]
```

### addCoins(request:​address:​amount:​)

``` swift
@discardableResult func addCoins(request: Request, address: AccountAddress, amount: [Coin]) throws -> [Coin]
```

### setCoins(request:​address:​amount:​)

``` swift
func setCoins(request: Request, address: AccountAddress, amount: [Coin]) throws
```

### isSendEnabled(request:​)

``` swift
func isSendEnabled(request: Request) -> Bool
```

### setSendEnabled(request:​enabled:​)

``` swift
func setSendEnabled(request: Request, enabled: Bool)
```

### isBlacklisted(address:​)

``` swift
func isBlacklisted(address: AccountAddress) -> Bool
```
