## Gas benchmark results

Related issue: https://github.com/tact-lang/jetton/issues/5

| Jetton Version - Gas Consumption | SimpleTransfer | JettonBurn | WalletDiscovery | avg. Factor|
|---------------------------------------|-----------------|-----------------|-----------------|-----------------|
| FunC reference                        | 0.0099692          | 0.0053376 | 0.002827999| 1x |
| Tact     | 0.0224328    | 0.010996799 | 0.006611199 | 2.22x|
| Tact without [address validation](https://github.com/tact-lang/tact/pull/1207)           | 0.0165316  | 0.011217199 | 0.006625198 | 2.03x |
