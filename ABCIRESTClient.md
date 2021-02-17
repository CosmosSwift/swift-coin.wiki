# ABCIRESTClient

``` swift
public struct ABCIRESTClient<Payload: RequestPayload>
```

## Initializers

### `init(url:threads:)`

``` swift
public init(url: String, threads: Int = 1)
```

## Methods

### `syncSend(payload:)`

``` swift
public func syncSend(payload: Payload) throws -> ResponseResult<Payload>
```
