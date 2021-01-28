# NameServiceApp

``` swift
public final class NameServiceApp: BaseApp, App
```

## Inheritance

[`BaseApp`](./BaseApp), [`App`](./App)

## Initializers

### `init(logger:database:commitMultiStoreTracer:loadLatest:invariantCheckPeriod:options:)`

``` swift
public init(logger: Logger, database: Database, commitMultiStoreTracer: Writer?, loadLatest: Bool, invariantCheckPeriod: UInt, options: ((BaseApp) -> Void)) throws
```

## Properties

### `defaultCLIHome`

``` swift
let defaultCLIHome = "\(home)/.nameservicecli"
```

### `defaultNodeHome`

``` swift
let defaultNodeHome = "\(home)/.nameserviced"
```

### `codec`

``` swift
let codec: Codec
```

### `moduleBasics`

``` swift
let moduleBasics
```

### `simulationManager`

``` swift
let simulationManager: SimulationManager? = nil
```

### `moduleAccountAddresses`

``` swift
var moduleAccountAddresses: [String: Bool]
```

## Methods

### `exportAppStateAndValidators(forZeroHeight:jailWhiteList:)`

``` swift
public func exportAppStateAndValidators(forZeroHeight: Bool, jailWhiteList: [String]) throws -> (JSON, [GenesisValidator])
```

### `configure()`

``` swift
public static func configure()
```

### `initChainer(request:initChainRequest:)`

``` swift
public func initChainer(request: Request, initChainRequest: RequestInitChain) -> ResponseInitChain
```

### `beginBlocker(request:beginBlockRequest:)`

``` swift
public func beginBlocker(request: Request, beginBlockRequest: RequestBeginBlock) -> ResponseBeginBlock
```

### `endBlocker(request:endBlockRequest:)`

``` swift
public func endBlocker(request: Request, endBlockRequest: RequestEndBlock) -> ResponseEndBlock
```

### `load(height:)`

``` swift
public func load(height: Int64) throws
```

### `makeCodec()`

``` swift
public static func makeCodec() -> Codec
```
