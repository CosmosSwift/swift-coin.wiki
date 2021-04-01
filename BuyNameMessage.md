# BuyNameMessage

``` swift
public struct BuyNameMessage: Message
```

## Inheritance

`Message`

## Initializers

### `init(name:bid:buyer:)`

``` swift
public init(name: String, bid: [Coin], buyer: AccountAddress)
```

## Properties

### `metaType`

``` swift
var metaType: MetaType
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
