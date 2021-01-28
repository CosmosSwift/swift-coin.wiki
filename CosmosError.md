# CosmosError

``` swift
public struct CosmosError: Swift.Error, Equatable
```

## Inheritance

`Equatable`, `Swift.Error`

## Initializers

### `init(codespace:code:description:)`

``` swift
public init(codespace: String, code: UInt32, description: String)
```

## Methods

### `wrap(error:description:)`

``` swift
static public func wrap(error: Swift.Error, description: String) -> Swift.Error
```
