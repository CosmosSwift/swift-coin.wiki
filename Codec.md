# Codec

``` swift
public class Codec
```

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `codec`

``` swift
let codec
```

## Methods

### `mustMarshalJSON(value:)`

``` swift
public func mustMarshalJSON<T: Encodable>(value: T) -> Data
```

### `marshalBinaryLengthPrefixed(value:)`

``` swift
public func marshalBinaryLengthPrefixed<T: Encodable>(value: T) throws -> Data
```

### `mustMarshalBinaryLengthPrefixed(value:)`

``` swift
public func mustMarshalBinaryLengthPrefixed<T: Encodable>(value: T) -> Data
```

### `unmarshalBinaryLengthPrefixed(data:)`

``` swift
public func unmarshalBinaryLengthPrefixed<T: Decodable>(data: Data) throws -> T
```

### `unmarshalJSON(data:)`

``` swift
public func unmarshalJSON<T: Decodable>(data: Data) throws -> T
```

### `mustUnmarshalJSON(data:)`

``` swift
public func mustUnmarshalJSON<T: Decodable>(data: Data) -> T
```

### `unmarshalBinaryBare(data:)`

``` swift
public func unmarshalBinaryBare<T: Decodable>(data: Data) throws -> T
```

### `marshalJSONIndent(value:)`

``` swift
public func marshalJSONIndent<T: Encodable>(value: T) throws -> Data
```

### `mustUnmarshalBinaryLength(data:)`

``` swift
public func mustUnmarshalBinaryLength<T: Decodable>(data: Data) -> T
```

### `mustUnmarshalBinaryLengthPrefixed(data:)`

``` swift
public func mustUnmarshalBinaryLengthPrefixed<T: Decodable>(data: Data) -> T
```

### `mustMarshalJSONIndent(value:)`

``` swift
public func mustMarshalJSONIndent<T: Encodable>(value: T) -> Data
```
