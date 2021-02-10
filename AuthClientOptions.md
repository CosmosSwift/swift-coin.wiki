# AuthClientOptions

``` swift
public struct AuthClientOptions: ParsableArguments
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `output`

``` swift
var output: OutputFormat = .text
```

### `node`

``` swift
var node: NodeURL = NodeURL(argument: "tcp://localhost:26657")!
```

### `height`

``` swift
var height: UInt64 = 0
```

### `chainId`

``` swift
var chainId: String
```
