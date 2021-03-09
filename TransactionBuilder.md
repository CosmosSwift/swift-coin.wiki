# TransactionBuilder

``` swift
public struct TransactionBuilder<Tx: Transaction>
```

## Initializers

### `init(accountNumber:sequence:gas:gasAdjustment:simulateAndExecute:chainID:memo:feeStructure:)`

``` swift
public init(accountNumber: UInt64, sequence: UInt64, gas: Flags.TransactionFlags.GasLimitPerTransaction, gasAdjustment: Double, simulateAndExecute: Bool, chainID: String, memo: String, feeStructure: FeeStructure) throws
```
