# DeleteNameMessage

``` swift
public struct DeleteNameMessage: Codable
```

## Inheritance

`Codable`, `Message`

## Initializers

### `init(name:owner:)`

``` swift
public init(name: String, owner: AccountAddress)
```

## Properties

### `metaType`

``` swift
let metaType: MetaType
```

### `route`

``` swift
var route: String
```

### `type`

``` swift
var type: String
```

### `signers`

``` swift
var signers: [AccountAddress]
```

### `toSign`

``` swift
var toSign: Data
```

## Methods

### `validateBasic()`

``` swift
public func validateBasic() throws
```
