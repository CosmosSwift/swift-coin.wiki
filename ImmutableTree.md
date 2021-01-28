# ImmutableTree

``` swift
public class ImmutableTree
```

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `version`

``` swift
let version: Int64
```

### `hash`

``` swift
var hash: Data?
```

## Methods

### `has(key:)`

``` swift
public func has(key: Data) -> Bool
```

### `get(key:)`

``` swift
public func get(key: Data) -> (index: Int64, value: Data?)
```
