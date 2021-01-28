# SupplyKeeper

``` swift
public struct SupplyKeeper
```

## Initializers

### `init(codec:storeKey:accountKeeper:bankKeeper:moduleAccountPermissions:)`

``` swift
public init(codec: Codec, storeKey: StoreKey, accountKeeper: AccountKeeper, bankKeeper: BankKeeper, moduleAccountPermissions: [String: [String]])
```

## Methods

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier
```
