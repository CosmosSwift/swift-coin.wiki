# BaseKeeper

``` swift
public final class BaseKeeper: BaseSendKeeper, BankKeeper
```

## Inheritance

[`BaseSendKeeper`](./BaseSendKeeper), [`BankKeeper`](./BankKeeper)

## Initializers

### `init(accountKeeper:paramSpace:blacklistedAddresses:)`

``` swift
public override init(accountKeeper: AccountKeeper, paramSpace: Subspace, blacklistedAddresses: [String: Bool])
```

## Methods

### `initGenesis(request:state:)`

InitGenesis initializes the bank module's state from a given genesis state.

``` swift
public func initGenesis(request: Request, state: BankGenesisState)
```

### `delegateCoins(request:delegatorAddress:moduleAccountAddress:amount:)`

``` swift
public func delegateCoins(request: Request, delegatorAddress: AccountAddress, moduleAccountAddress: AccountAddress, amount: [Coin]) throws
```

### `undelegateCoins(request:moduleAccountAddress:delegatorAddress:amount:)`

``` swift
public func undelegateCoins(request: Request, moduleAccountAddress: AccountAddress, delegatorAddress: AccountAddress, amount: [Coin]) throws
```

### `inputOutputCoins(request:inputs:outputs:)`

``` swift
public func inputOutputCoins(request: Request, inputs: [Input], outputs: [Output]) throws
```

### `sendCoins(request:fromAddress:toAddress:amount:)`

``` swift
public func sendCoins(request: Request, fromAddress: AccountAddress, toAddress: AccountAddress, amount: [Coin]) throws
```

### `subtractCoins(requet:address:amount:)`

``` swift
public func subtractCoins(requet: Request, address: AccountAddress, amount: [Coin]) throws -> [Coin]
```

### `addCoins(request:address:amount:)`

``` swift
@discardableResult public func addCoins(request: Request, address: AccountAddress, amount: [Coin]) throws -> [Coin]
```

### `setCoins(request:address:amount:)`

``` swift
public func setCoins(request: Request, address: AccountAddress, amount: [Coin]) throws
```

### `isSendEnabled(request:)`

``` swift
public func isSendEnabled(request: Request) -> Bool
```

### `setSendEnabled(request:enabled:)`

``` swift
public func setSendEnabled(request: Request, enabled: Bool)
```

### `isBlacklisted(address:)`

``` swift
public func isBlacklisted(address: AccountAddress) -> Bool
```

### `coins(request:address:)`

``` swift
public func coins(request: Request, address: AccountAddress) -> [Coin]?
```

### `hasCoins(request:address:amount:)`

``` swift
public func hasCoins(request: Request, address: AccountAddress, amount: [Coin]) -> Bool
```
