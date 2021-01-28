# NameServiceAppModule

``` swift
public final class NameServiceAppModule: NameServiceAppModuleBasic, AppModule
```

## Inheritance

[`NameServiceAppModuleBasic`](./NameServiceAppModuleBasic), [`AppModule`](./AppModule)

## Initializers

### `init(keeper:coinKeeper:)`

``` swift
public init(keeper: NameServiceKeeper, coinKeeper: BankKeeper)
```

## Properties

### `route`

``` swift
var route: String
```

### `querierRoute`

``` swift
var querierRoute: String
```

## Methods

### `registerInvariants(in:)`

``` swift
public func registerInvariants(in invariantRegistry: InvariantRegistry)
```

### `makeHandler()`

``` swift
public func makeHandler() -> Handler?
```

### `makeQuerier()`

``` swift
public func makeQuerier() -> Querier?
```

### `initGenesis(request:json:)`

``` swift
public func initGenesis(request: Request, json: JSON) -> [ValidatorUpdate]
```

### `exportGenesis(request:)`

``` swift
public func exportGenesis(request: Request) -> JSON
```

### `beginBlock(request:beginBlockRequest:)`

``` swift
public func beginBlock(request: Request, beginBlockRequest: RequestBeginBlock)
```

### `endBlock(request:endBlockRequest:)`

``` swift
public func endBlock(request: Request, endBlockRequest: RequestEndBlock) -> [ValidatorUpdate]
```
