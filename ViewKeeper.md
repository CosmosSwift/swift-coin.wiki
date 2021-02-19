# ViewKeeper

``` swift
public protocol ViewKeeper
```

## Requirements

### coins(request:​address:​)

``` swift
func coins(request: Request, address: AccountAddress) -> [Coin]?
```

### hasCoins(request:​address:​amount:​)

``` swift
func hasCoins(request: Request, address: AccountAddress, amount: [Coin]) -> Bool
```
