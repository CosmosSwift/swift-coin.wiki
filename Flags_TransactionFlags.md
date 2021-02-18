# Flags.TransactionFlags

``` swift
public struct TransactionFlags: ParsableArguments
```

## Inheritance

`ParsableArguments`

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `node`

``` swift
var node: NodeURL = NodeURL(argument: "tcp://localhost:26657")!
```

### `height`

``` swift
var height: Int = 0
```

### `output`

``` swift
var output: OutputFormat = .text
```

### `chainId`

``` swift
var chainId: String
```
