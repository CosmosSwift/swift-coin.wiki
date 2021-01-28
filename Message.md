# Message

``` swift
public protocol Message: ProtocolCodable
```

## Inheritance

[`ProtocolCodable`](./ProtocolCodable)

## Requirements

### route

``` swift
var route: String
```

### type

``` swift
var type: String
```

### validateBasic()

``` swift
func validateBasic() throws
```

### signedData

``` swift
var signedData: Data
```

### signers

``` swift
var signers: [AccountAddress]
```
