# Transaction

``` swift
public protocol Transaction: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### messages

``` swift
var messages: [Message]
```

### validateBasic()

``` swift
func validateBasic() throws
```
