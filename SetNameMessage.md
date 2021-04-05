# SetNameMessage

``` swift
public struct SetNameMessage: Codable, Message
```

## Inheritance

`Codable`, `Message`

## Initializers

### `init(name:value:owner:)`

``` swift
public init(name: String, value: String, owner: AccountAddress)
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

### `toSign`

``` swift
var toSign: Data
```

### `signers`

``` swift
var signers: [AccountAddress]
```

## Methods

### `validateBasic()`

``` swift
public func validateBasic() throws
```
