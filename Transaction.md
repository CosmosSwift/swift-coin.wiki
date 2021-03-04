# Transaction

``` swift
public protocol Transaction: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### encoded

``` swift
var encoded: Data?
```

### messages

``` swift
var messages: [Message]
```

### validateBasic()

``` swift
func validateBasic() throws
```
