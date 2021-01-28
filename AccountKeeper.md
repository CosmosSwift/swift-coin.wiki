# AccountKeeper

``` swift
public struct AccountKeeper
```

## Initializers

### `init(codec:key:paramstore:proto:)`

``` swift
public init(codec: Codec, key: StoreKey, paramstore: Subspace, proto: @escaping () -> Account)
```

## Methods

### `makeAccountWithAddress(request:address:)`

``` swift
public func makeAccountWithAddress(request: Request, address: AccountAddress) -> BaseAccount
```

### `makeAccount(request:account:)`

``` swift
public func makeAccount(request: Request, account: Account) -> Account
```

### `account(request:address:)`

``` swift
public func account(request: Request, address: AccountAddress) -> Account?
```

### `allAccounts(request:)`

``` swift
public func allAccounts(request: Request) -> [Account]
```

### `setAccount(request:account:)`

``` swift
public func setAccount<A: Account>(request: Request, account: A)
```

### `iterateAccounts(request:process:)`

``` swift
public func iterateAccounts(request: Request, process: (Account) -> Bool)
```

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier
```
