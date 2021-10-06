<!--
## Overview
### [`config`](#config-command)
### [`keys`](#keys-command)
### [`rest-server`](#rest-server-command)
### [`status`](#status-command)
### [`version`](#version-command)

### `tx` and `query`
Stratos-chain `tx` and `query` commands can be classified by the following modules

#### [`bank`](#bank-module)
* transaction: [`send`](#-send)

#### [`distribution`](#distribution-module)
* transactions: [`withdraw-rewards`](#-dwithdraw-rewards)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`withdraw-all-rewards`](#-withdraw-all-rewards)
* queries: [`rewards`](#rewards)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`commission`](#commission)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`validator-outstanding-rewards`](#validator-outstanding-rewards)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`community-pool`](#community-pool)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`params`](#distribution-params)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`slashes`](#slashes)

#### [`gov`](#gov-module)
* transactions: [`submit-proposal`](#-submit-proposal)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposit`](#-deposit)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`vote`](#-vote)
* queries: [`proposal`](#proposal)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`proposals`](#proposals)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`vote`](#vote)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`votes`](#votes)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposit`](#deposit)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposits`](#deposits)

#### [`slashing`](#slashing-module)
* transaction: [`unjail`](#-unjail)
* queries: [`signing-info`](#signing-info)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`params`](#slashing-params)

#### [`staking`](#staking-module)
* transactions: [`delegate`](#-delegate)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`redelegate`](#-redelegate)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`unbond`](#-unbond)
[`create-validator`](#-create-validator)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`edit-validator`](#-edit-validator)
* queries: [`delegation`](#delegation)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`delegations`](#delegations)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`delegations-to`](#delegations-to)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`unbonding-delegation`](#unbonding-delegation)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`unbonding-delegations`](#unbonding-delegations)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`unbonding-delegations-from`](#unbonding-delegations-from)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`redelegation`](#redelegation)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`redelegations`](#redelegations)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`redelegations-from`](#redelegations-from)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`validator`](#validator)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`validators`](#validators)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`pool`](#pool)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`params`](#staking-params)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`historical-info`](#historical-info)

#### [`Miscellaneous`](#-Miscellaneous)
* queries: [`account`](#account)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`tendermint-validator-set`](#tendermint-validator-set)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`block`](#block)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`txs`](#txs)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`tx`](#tx)

#### [`proof of traffic(pot)`](#pot-module) [`To Be Updated`]

* transaction: [`report`](#-report)
* query: [`report`](#report)

#### [`register`](#register-module) [`To Be Updated`]
* transactions: [`create-resource-node`](#-create-resource-node)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`remove-resource-node`](#-remove-resource-node)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`create-indexing-node`](#-create-indexing-node)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`remove-indexing-node`](#-remove-indexing-node)
* queries: [`get-resource-nodes`](#get-resource-nodes)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`get-indexing-nodes`](#get-indexing-nodes) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`get-network-ids`](#get-network-ids)

#### [sds](#sds-module) [`To Be Updated`]
* transactions: [`upload`](#-upload)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`prepay`](#-prepay`)
* queries: [`upload`](#upload)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`prepay`](#prepay`)
  <br>

***
-->


<!--
### `tx` and `query` Commands:
-->

## `bank` Module

### Transactions

#### -[`send`](#-send)

Create and sign a `send` transaction.

```shell
Usage:
  stchaincli tx send <from_key_or_address> <to_address> <amount> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for send
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

```shell
Global Flags(can be used for all stchaincli commands):
      --chain-id string   Chain ID of tendermint node
  -e, --encoding string   Binary encoding (hex|b64|btc) (default "hex")
      --home string       directory for config and data (default "/home/hong/.stchaincli")
  -o, --output string     Output format (text|json) (default "text")
      --trace             print out full stack trace on errors
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
    stchaincli tx send st1kuhyf59qvukk8r5manky062d6c66utvytm7az6 st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz  1000000ustos --fees 100ustos --home=./node2/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
```
Output:

```shell
root@3200b05c02b9:/stchaind# ./stchaincli tx send st1kuhyf59qvukk8r5manky062d6c66utvytm7az6 st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz  1000000ustos --fees 100ustos --home=./node2/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
    {"chain_id":"test-chain-localnet","account_number":"2","sequence":"20","fee":{"amount":[{"denom":"ustos","amount":"100"}],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgSend","value":{"from_address":"st1kuhyf59qvukk8r5manky062d6c66utvytm7az6","to_address":"st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz","amount":[{"denom":"ustos","amount":"1000000"}]}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 0BFC71FFAFCB4554A95586E7C63042698F5E1D1BD5443B09C36F6FC2C3FFA737
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
```
Check this tx:
```shell
root@3200b05c02b9:/stchaind# ./stchaincli query tx 0BFC71FFAFCB4554A95586E7C63042698F5E1D1BD5443B09C36F6FC2C3FFA737 --chain-id=test-chain-localnet
    height: 9765
    txhash: 0BFC71FFAFCB4554A95586E7C63042698F5E1D1BD5443B09C36F6FC2C3FFA737
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"send"},{"key":"sender","value":"st1kuhyf59qvukk8r5manky062d6c66utvytm7az6"},{"key":"module","value":"bank"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz"},{"key":"sender","value":"st1kuhyf59qvukk8r5manky062d6c66utvytm7az6"},{"key":"amount","value":"1000000ustos"}]}]}]'
    logs:
    - msgindex: 0
    log: ""
    events:
    - type: message
    attributes:
    - key: action
    value: send
    - key: sender
    value: st1kuhyf59qvukk8r5manky062d6c66utvytm7az6
    - key: module
    value: bank
    - type: transfer
    attributes:
    - key: recipient
    value: st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz
    - key: sender
    value: st1kuhyf59qvukk8r5manky062d6c66utvytm7az6
    - key: amount
    value: 1000000ustos
    info: ""
    gaswanted: 200000
    gasused: 64559
    tx:
    msg:
    - from_address: st1kuhyf59qvukk8r5manky062d6c66utvytm7az6
    to_address: st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz
    amount:
    - denom: ustos
    amount: "1000000"
    fee:
    amount:
    - denom: ustos
    amount: "100"
    gas: 200000
    signatures:
    - |
    pubkey: stpub1addwnpepq0dx083vc4gn3f5quc2znpt4qx39cyxg52lu28fp2r2nnky7yaxsur40qny
    signature: !!binary |
    v1E4ABuErs6lHP6mjLLyUkOa0SqyV1cICHLwdzjWORRLiA1XGD1fWgbweLUNmI/XNBoBYp
    YvodHGm3VRfg7C6A==
    memo: ""
    timestamp: "2021-07-13T17:42:14Z"
```
</details>

<br>


***

## `distribution` Module

### Transactions

#### -[`withdraw-rewards`](#-withdraw-rewards)

Withdraw rewards from a given delegation address and optionally withdraw validator's commission if the delegation address given is a validator operator.

```shell
Usage:
  stchaincli tx distribution withdraw-rewards <validator-addr> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --commission               also withdraw validator's commission
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw-rewards
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx distribution withdraw-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@6bbc3df12381:/stchaind# ./stchaincli tx distribution withdraw-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"15","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgWithdrawDelegationReward","value":{"delegator_address":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","validator_address":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: C92736046083751DE178D536CCFE92B3640077969747B242D620920A337B8A8A
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@6bbc3df12381:/stchaind# ./stchaincli query tx C92736046083751DE178D536CCFE92B3640077969747B242D620920A337B8A8A --chain-id=test-chain-localnet
    height: 632
    txhash: C92736046083751DE178D536CCFE92B3640077969747B242D620920A337B8A8A
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw_delegator_reward"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"module","value":"distribution"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"amount","value":"44687156702ustos"}]},{"type":"withdraw_rewards","attributes":[{"key":"amount","value":"44687156702ustos"},{"key":"validator","value":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: withdraw_delegator_reward
        - key: sender
          value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
        - key: module
          value: distribution
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: transfer
        attributes:
        - key: recipient
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: sender
          value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
        - key: amount
          value: 44687156702ustos
      - type: withdraw_rewards
        attributes:
        - key: amount
          value: 44687156702ustos
        - key: validator
          value: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
    info: ""
    gaswanted: 200000
    gasused: 90321
    tx:
      msg:
      - delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          YEPl323XwTwdwOHd3W21jNLiJixV6VNfoXTqqoQ/AyNbsvCpXGIj7y9QOk9vw3AF/7wuki
          qYb8o05emnXqRRpA==
      memo: ""
    timestamp: "2021-07-22T19:43:57Z"
```
</details>


#### -[`withdraw-all-rewards`](#-withdraw-all-rewards)

Withdraw all delegation rewards for a delegator.

```shell
Usage:
    stchaincli tx distribution withdraw-all-rewards [flags]

Flags:
    -a, --account-number uint      The account number of the signing account (offline mode only)
    -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
    --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
    --fees string              Fees to pay along with transaction; eg: 10ustos
    --from string              Name or address of private key with which to sign
    --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
    --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
    --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
    --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
    -h, --help                     help for withdraw-all-rewards
    --indent                   Add indent to JSON response
    --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
    --ledger                   Use a connected Ledger device
    --max-msgs int             Limit the number of messages per tx (0 for unlimited) (default 5)
    --memo string              Memo to send along with transaction
    --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
    -s, --sequence uint            The sequence number of the signing account (offline mode only)
    --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
    -y, --yes                      Skip tx broadcasting prompt confirmation
```
<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx distribution withdraw-all-rewards --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@16f9159566cf:/stchaind# ./stchaincli tx distribution withdraw-all-rewards --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"16","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgWithdrawDelegationReward","value":{"delegator_address":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","validator_address":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@16f9159566cf:/stchaind# ./stchaincli query tx 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08 --chain-id=test-chain-localnet
    height: 657
    txhash: 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw_delegator_reward"},{"key":"module","value":"distribution"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"withdraw_rewards","attributes":[{"key":"amount"},{"key":"validator","value":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: withdraw_delegator_reward
        - key: module
          value: distribution
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: withdraw_rewards
        attributes:
        - key: amount
          value: ""
        - key: validator
          value: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
    info: ""
    gaswanted: 200000
    gasused: 76692
    tx:
      msg:
      - delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          G3TKyP6/AUgIrmdqWCcBFFB9KK/+5bFwZ/VoLVMUGrMnamLFEOFIEoRhwsRSja3Wr4NgvS
          bX1y72qWdgDGraAQ==
      memo: ""
    timestamp: "2021-07-22T19:56:53Z"
```

</details>

<br>

### Queries

#### [`commission`](#commission)

Query validator commission rewards from delegators to that validator.

```shell
Usage:
  stchaincli query distribution commission <validator> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for commission
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><code>commission</code>Example</summary>

Query command:
```shell
stchaincli query distribution commission stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet --height=9765
```

Output:
````shell
root@3200b05c02b9:/stchaind# ./stchaincli query distribution commission stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa --chain-id=test-chain-localnet --height=9765
- denom: ustos
  amount: "108168326038.353750000000000000"
````

</details>

<br>

#### [`rewards`](#rewards)

Query all rewards earned by a delegator, optionally restrict to rewards from a single validator.

```shell
Usage:
  stchaincli query distribution rewards <delegator-addr> <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for rewards
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><code>rewards</code>Example</summary>

Query command:
```shell
stchaincli query distribution rewards st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet --height=9765
```

Output:
````shell
root@3200b05c02b9:/stchaind# ./stchaincli query distribution rewards st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet --height=9765
rewards:
- validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
reward:
- denom: ustos
amount: "973479288285.393750000000000000"
total:
- denom: ustos
amount: "973479288285.393750000000000000"
````

</details>

<br>

#### [`validator-outstanding-rewards`](#validator-outstanding-rewards)

Query distribution outstanding (un-withdrawn) rewards for a validator and all their delegations.

```shell
Usage:
  stchaincli query distribution validator-outstanding-rewards <validator> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for validator-outstanding-rewards
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><code>validator-outstanding-rewards</code>Example</summary>

Query command:
```shell
stchaincli query distribution validator-outstanding-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet --height=9765
```

Output:
````shell
root@3200b05c02b9:/stchaind# ./stchaincli query distribution validator-outstanding-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet --height=9765
- denom: ustos
  amount: "1081643653650.437500000000000000"
````

</details>

<br>

#### [`community-pool`](#community-pool)

Query all coins in the community pool which is under Governance control.

```shell
Usage:
  stchaincli query distribution community-pool [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for community-pool
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><code>community-pool</code>Example</summary>

Query command:
```shell
stchaincli query distribution community-pool --chain-id=test-chain-localnet --height=9765
```

Output:
````shell
root@3200b05c02b9:/stchaind# ./stchaincli query distribution community-pool --chain-id=test-chain-localnet --height=9765
- denom: ustos
  amount: "88300342740.300000000000000000"
````

</details>

<br>

#### [`slashes`](#slashes)

Query all slashes of a validator for a given block range.

```shell
Usage:
  stchaincli query distribution slashes <validator> <start-height> <end-height> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for slashes
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><code>slashes</code>Example</summary>

Query command:
```shell
stchaincli query distribution slashes stvaloper1095s2f3m60qz48spy3wr52gw8xmy7xqywnxnrq 0 5000 --chain-id=test-chain-localnet
```

Output:
````shell
root@3832eaaa3ca6:/stchaind# ./stchaincli query distribution slashes stvaloper1095s2f3m60qz48spy3wr52gw8xmy7xqywnxnrq 0 5000 --chain-id=test-chain-localnet
- validator_period: 2
  fraction: "0.009900000099000001"
````

</details>

<br>

#### [`distribution-params`](#distribution-params)

Query distribution params.

```shell
Usage:
  stchaincli query distribution params [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for params
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><code>params</code>Example</summary>

Query command:
```shell
 stchaincli query distribution params --chain-id=test-chain-localnet
```

Output:
````shell
root@3832eaaa3ca6:/stchaind# ./stchaincli query distribution params --chain-id=test-chain-localnet
    community_tax: "0.020000000000000000"
    base_proposer_reward: "0.010000000000000000"
    bonus_proposer_reward: "0.040000000000000000"
    withdraw_addr_enabled: true
````

</details>

<br>

***

## `gov` Module

### Transactions

#### -[`submit-proposal`](#-submit-proposal)

Submit a proposal along with an initial deposit. Proposal title, description, type and deposit can be given directly or through a proposal JSON file.

Except for itself, the command `submit-proposal` also provides three sub-commands, `param-change`, `community-pool-spend` and `software-upgrade`, to submit a proposal for changing global parameters, distributing funds in `community-pool` and upgrading software.

```shell
Usage:
  stchaincli tx gov submit-proposal [flags]
  stchaincli tx gov submit-proposal [command]

Available Commands:
  param-change         Submit a parameter change proposal
  community-pool-spend Submit a community pool spend proposal
  software-upgrade     Submit a software upgrade proposal

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --deposit string           deposit of proposal
      --description string       description of proposal
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for submit-proposal
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --proposal string          proposal file path (if this path is given, other proposal flags are ignored)
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --title string             title of proposal
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
      --type string              proposalType of proposal, types: text/parameter_change/software_upgrade
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
    <summary><b><code>submit-proposal</code> Example </b></summary>

```shell
stchaincli tx gov submit-proposal <proposal.json> --from [key/address]
```
Where `proposal.json` contains:
```json
    {
      "title": "Test Proposal",
      "description": "My awesome proposal",
      "type": "Text",
      "deposit": "10ustos"
    }
```

Which is equivalent to:
```shell
stchaincli tx gov submit-proposal --title="Test Proposal" --description="My awesome proposal" --type="Text" --deposit="10ustos" --from=[key/address]
```

`submit-proposal` Tx command:
```shell
stchaincli tx gov submit-proposal --title="Test Proposal" --description="My awesome proposal" --type="Text" --deposit="10000ustos" --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@2f273c228ab8:/stchaind# ./stchaincli tx gov submit-proposal --title="Test Proposal" --description="My awesome proposal" --type="Text" --deposit="10000ustos" --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"17","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgSubmitProposal","value":{"content":{"type":"cosmos-sdk/TextProposal","value":{"title":"Test Proposal","description":"My awesome proposal"}},"initial_deposit":[{"denom":"ustos","amount":"10000"}],"proposer":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 3AFD20D0B32674439784262C17ACF10D23ABA77E88F351128B927B9BC9A36DFC
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@5457f7ae0c06:/stchaind# ./stchaincli query tx 3AFD20D0B32674439784262C17ACF10D23ABA77E88F351128B927B9BC9A36DFC --chain-id=test-chain-localnet
    height: 675
    txhash: 3AFD20D0B32674439784262C17ACF10D23ABA77E88F351128B927B9BC9A36DFC
    codespace: ""
    code: 0
    data: "0000000000000005"
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"submit_proposal"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"module","value":"governance"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"proposal_deposit","attributes":[{"key":"amount","value":"10000ustos"},{"key":"proposal_id","value":"5"}]},{"type":"submit_proposal","attributes":[{"key":"proposal_id","value":"5"},{"key":"proposal_type","value":"Text"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"amount","value":"10000ustos"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: submit_proposal
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: module
          value: governance
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: proposal_deposit
        attributes:
        - key: amount
          value: 10000ustos
        - key: proposal_id
          value: "5"
      - type: submit_proposal
        attributes:
        - key: proposal_id
          value: "5"
        - key: proposal_type
          value: Text
      - type: transfer
        attributes:
        - key: recipient
          value: st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: amount
          value: 10000ustos
    info: ""
    gaswanted: 200000
    gasused: 74304
    tx:
      msg:
      - content:
          title: Test Proposal
          description: My awesome proposal
        initial_deposit:
        - denom: ustos
          amount: "10000"
        proposer: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          63Ui0EHfcWmcW9TLT2nyL3J2ezQ5NEMGJNBWxDAfKYAIEUj7iD60+l1tAvFJPdc+f200Jb
          D6lbWzLR7miWLIvg==
      memo: ""
    timestamp: "2021-07-23T01:56:52Z"
```
</details>

<details>
<summary><b><code>param-change</code> Example</b></summary>

Submit a parameter proposal along with an initial deposit. The proposal details must be supplied via a JSON file. For values that contains objects, only non-empty fields will be updated.

```shell
Usage:
  stchaincli tx gov submit-proposal param-change <proposal-file> [flags]
```

`param-change` tx command:
```shell
stchaincli tx gov submit-proposal param-change ./helpers/param_change.json --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Suppose we need to change the `MaxValidators` in `staking` Module, so the `proposal.json` could be:

```json
    {
      "title": "Param-Change Staking MaxValidators to 100",
      "description": "This is a test to update MaxValidators to 100 in staking Module",
      "changes": [
        {
          "subspace": "staking",
          "key": "MaxValidators",
          "value": 100
        }
      ],
      "deposit": [
        {
          "denom": "ustos",
          "amount": "10000"
        }
      ]
    }
```
Output:
````shell
root@58193221ca9f:/stchaind# ./stchaincli tx gov submit-proposal param-change ./helpers/param_change.json --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"12","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgSubmitProposal","value":{"content":{"type":"cosmos-sdk/ParameterChangeProposal","value":{"title":"Param-Change Staking MaxValidators to 100","description":"This is a test to update MaxValidators to 100 in staking Module","changes":[{"subspace":"staking","key":"MaxValidators","value":"100"}]}},"initial_deposit":[{"denom":"ustos","amount":"10000"}],"proposer":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 109218F2DF23FCF61E3A6139AADBF87E07BDAA5953C753CAEB640184428C8397
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@2883ff24d222:/stchaind# ./stchaincli query tx 109218F2DF23FCF61E3A6139AADBF87E07BDAA5953C753CAEB640184428C8397 --chain-id=test-chain-localnet
    height: 547
    txhash: 109218F2DF23FCF61E3A6139AADBF87E07BDAA5953C753CAEB640184428C8397
    codespace: ""
    code: 0
    data: "0000000000000004"
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"submit_proposal"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"module","value":"governance"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"proposal_deposit","attributes":[{"key":"amount","value":"10000ustos"},{"key":"proposal_id","value":"4"}]},{"type":"submit_proposal","attributes":[{"key":"proposal_id","value":"4"},{"key":"proposal_type","value":"ParameterChange"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"amount","value":"10000ustos"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: submit_proposal
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: module
          value: governance
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: proposal_deposit
        attributes:
        - key: amount
          value: 10000ustos
        - key: proposal_id
          value: "4"
      - type: submit_proposal
        attributes:
        - key: proposal_id
          value: "4"
        - key: proposal_type
          value: ParameterChange
      - type: transfer
        attributes:
        - key: recipient
          value: st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: amount
          value: 10000ustos
    info: ""
    gaswanted: 200000
    gasused: 87032
    tx:
      msg:
      - content:
          title: Param-Change Staking MaxValidators to 100
          description: This is a test to update MaxValidators to 100 in staking Module
          changes:
          - subspace: staking
            key: MaxValidators
            value: "100"
        initial_deposit:
        - denom: ustos
          amount: "10000"
        proposer: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          NOaXaq2Ie9e8Ie5WknWN2qCiQ6dM2Xkz3FEJhy2MLQ1H3EFrckCGWFurq7gKkdZRXz0UxF
          25iz66UwFCb+gKPw==
      memo: ""
    timestamp: "2021-07-19T20:48:52Z"

```
</details>

<details>
<summary><b><code>community-pool-spend</code> Example</b></summary>

Submit a community pool spend proposal along with an initial deposit. The proposal details must be supplied via a JSON file.

```shell
Usage:
  stchaincli tx gov submit-proposal community-pool-spend <proposal-file> [flags]
```

`community-pool-spend` tx command:
```shell
stchaincli tx gov submit-proposal community-pool-spend ./helpers/param_change.json --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Suppose we need to change the `MaxValidators` in `staking` Module, so the `proposal.json` could be:

```json
    {
      "title": "Community Pool Spend",
      "description": "Pay me some STOSes!",
      "recipient": "st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda",
      "amount": [
        {
          "denom": "ustos",
          "amount": "100000"
        }
      ],
      "deposit": [
        {
          "denom": "ustos",
          "amount": "10000"
        }
      ]
    }

```
Output:
````shell
root@bfe6fc083b38:/stchaind# ./stchaincli tx gov submit-proposal community-pool-spend ./helpers/param_change.json --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"18","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgSubmitProposal","value":{"content":{"type":"cosmos-sdk/CommunityPoolSpendProposal","value":{"title":"Community Pool Spend","description":"Pay me some STOSes!","recipient":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","amount":[{"denom":"ustos","amount":"100000"}]}},"initial_deposit":[{"denom":"ustos","amount":"10000"}],"proposer":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 27618F2DB94E91BD9402595D931FDA834E56EB02541BEDF0268A63A85C7D2403
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@bfe6fc083b38:/stchaind# ./stchaincli query tx 27618F2DB94E91BD9402595D931FDA834E56EB02541BEDF0268A63A85C7D2403 --chain-id=test-chain-localnet
    height: 713
    txhash: 27618F2DB94E91BD9402595D931FDA834E56EB02541BEDF0268A63A85C7D2403
    codespace: ""
    code: 0
    data: "0000000000000006"
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"submit_proposal"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"module","value":"governance"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"proposal_deposit","attributes":[{"key":"amount","value":"10000ustos"},{"key":"proposal_id","value":"6"}]},{"type":"submit_proposal","attributes":[{"key":"proposal_id","value":"6"},{"key":"proposal_type","value":"CommunityPoolSpend"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"amount","value":"10000ustos"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: submit_proposal
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: module
          value: governance
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: proposal_deposit
        attributes:
        - key: amount
          value: 10000ustos
        - key: proposal_id
          value: "6"
      - type: submit_proposal
        attributes:
        - key: proposal_id
          value: "6"
        - key: proposal_type
          value: CommunityPoolSpend
      - type: transfer
        attributes:
        - key: recipient
          value: st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: amount
          value: 10000ustos
    info: ""
    gaswanted: 200000
    gasused: 95893
    tx:
      msg:
      - content:
          title: Community Pool Spend
          description: Pay me some STOSes!
          recipient: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
          amount:
          - denom: ustos
            amount: "100000"
        initial_deposit:
        - denom: ustos
          amount: "10000"
        proposer: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          EjVDAOh/ohAQhwxZ/x9L8RXyY+Bzp64GW/dYViEs/IJcEyWo08MzbwAXLoUtrwZNvu8m6p
          cupB+rtWXT127ZWA==
      memo: ""
    timestamp: "2021-07-23T03:12:29Z"

```
</details>


<details>
<summary><b><code>software-upgrade</code> Example</b></summary>

Submit a software upgrade along with an initial deposit.
```shell
Usage:
  stchaincli tx gov submit-proposal software-upgrade <name> (--upgrade-height [height] | --upgrade-time [time]) (--upgrade-info [info]) [flags]
```

`software-upgrade` tx command:
```shell
stchaincli tx gov submit-proposal software-upgrade=“v0.3.1” --upgrade-height=1000 --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --description=test1 --title=test1 --deposit=1000ustos --info=testinfo --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
</details>

<br>

#### -[`deposit`](#-deposit)

Deposit tokens for an active proposal by `proposal-id` which can be found with the command `stchaincli query gov proposals`.

````shell
Usage:
  stchaincli tx gov deposit <proposal-id> <deposit> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for deposit
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
````

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx gov deposit 7 100000000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@bfe6fc083b38:/stchaind# ./stchaincli tx gov deposit 7 100000000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"21","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgDeposit","value":{"proposal_id":"7","depositor":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","amount":[{"denom":"ustos","amount":"100000000"}]}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: CCC6A5BC463CA75533471A9DDCCC60CEE876D665B268861DEFE80D009DD668C7
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@00af23eab845:/stchaind# ./stchaincli query tx CCC6A5BC463CA75533471A9DDCCC60CEE876D665B268861DEFE80D009DD668C7 --chain-id=test-chain-localnet
    height: 3676
    txhash: CCC6A5BC463CA75533471A9DDCCC60CEE876D665B268861DEFE80D009DD668C7
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"deposit"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"module","value":"governance"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"proposal_deposit","attributes":[{"key":"amount","value":"100000000ustos"},{"key":"proposal_id","value":"7"},{"key":"voting_period_start","value":"7"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"amount","value":"100000000ustos"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: deposit
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: module
          value: governance
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: proposal_deposit
        attributes:
        - key: amount
          value: 100000000ustos
        - key: proposal_id
          value: "7"
        - key: voting_period_start
          value: "7"
      - type: transfer
        attributes:
        - key: recipient
          value: st10d07y265gmmuvt4z0w9aw880jnsr700jx08hhw
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: amount
          value: 100000000ustos
    info: ""
    gaswanted: 200000
    gasused: 79423
    tx:
      msg:
      - proposal_id: 7
        depositor: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        amount:
        - denom: ustos
          amount: "100000000"
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          mkY3kAwHgdjqa5QLxZbp2v8ui74LXQCxZxo5BsI6/RslbkHRJge5CUxLgPaPuyY89bI6wv
          9ga7D0nsulK+dfdw==
      memo: ""
    timestamp: "2021-07-23T14:40
```

</details>

<br>

#### -[`vote`](#-vote)

Submit a vote for an active proposal. Vote options include `yes`/`no`/`no_with_veto`/`abstain`.

```shell
Usage:
    stchaincli tx gov vote <proposal-id> <option> [flags] --from [key/address]

Flags:
    -a, --account-number uint      The account number of the signing account (offline mode only)
    -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
    --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
    --fees string              Fees to pay along with transaction; eg: 10ustos
    --from string              Name or address of private key with which to sign
    --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
    --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
    --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
    --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
    -h, --help                     help for vote
    --indent                   Add indent to JSON response
    --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
    --ledger                   Use a connected Ledger device
    --memo string              Memo to send along with transaction
    --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
    -s, --sequence uint            The sequence number of the signing account (offline mode only)
    --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
    -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx gov vote 7 yes --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda  --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test

...
```
Output:
````shell
root@bfe6fc083b38:/stchaind# ./stchaincli tx gov vote 7 yes --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda  --home=./node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test 
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"22","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgVote","value":{"proposal_id":"7","voter":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","option":"Yes"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 49BD8E49651EB0976E6FC364A9F611A16C3146922D42E64144DC0DE4F45FA3D5
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@00af23eab845:/stchaind# ./stchaincli query tx 49BD8E49651EB0976E6FC364A9F611A16C3146922D42E64144DC0DE4F45FA3D5 --chain-id=test-chain-localnet
height: 3678
txhash: 49BD8E49651EB0976E6FC364A9F611A16C3146922D42E64144DC0DE4F45FA3D5
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"vote"},{"key":"module","value":"governance"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"proposal_vote","attributes":[{"key":"option","value":"Yes"},{"key":"proposal_id","value":"7"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: vote
    - key: module
      value: governance
    - key: sender
      value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
  - type: proposal_vote
    attributes:
    - key: option
      value: "Yes"
    - key: proposal_id
      value: "7"
info: ""
gaswanted: 200000
gasused: 38652
tx:
  msg:
  - proposal_id: 7
    voter: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
    option: 1
  fee:
    amount: []
    gas: 200000
  signatures:
  - |
    pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
    signature: !!binary |
      wtqYpaFI38RzsI1DZwttZ6FHwFanlZET5gPhbWb86hN2XS2dAne13jNUlFMmWJvjhZlrL2
      qvMmpYaYH8sN9YEg==
  memo: ""
timestamp: "2021-07-23T14:40:57Z"

```

</details>

<br>

### Queries

#### [`proposal`](#proposal)

Query details for a proposal. You can find the `proposal-id` by running `stchaincli query gov proposals`

````shell
Usage:
  stchaincli query gov proposal <proposal-id> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for proposal
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses
````

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov proposal 7 --chain-id=test-chain-localnet
```

Output:
````shell
root@bfe6fc083b38:/stchaind# ./stchaincli query gov proposal 7 --chain-id=test-chain-localnet
    content:
      title: Param-Change Staking MaxValidators to 100
      description: This is a test to update MaxValidators to 100 in staking Module
      changes:
      - subspace: staking
        key: MaxValidators
        value: "100"
    id: 7
    proposal_status: 3
    final_tally_result:
      "yes": "400000000"
      abstain: "0"
      "no": "0"
      no_with_veto: "0"
    submit_time: 2021-07-23T14:40:04.976927421Z
    deposit_end_time: 2021-07-23T14:41:44.976927421Z
    total_deposit:
    - denom: ustos
      amount: "100010000"
    voting_start_time: 2021-07-23T14:40:41.961523583Z
    voting_end_time: 2021-07-23T14:42:21.961523583Z
````
</details>

<br>

#### [`proposals`](#proposals)

Query details of all proposals with optional filters(flags).

````shell
Usage:
  stchaincli query gov proposals [flags]

Flags:
      --depositor string   (optional) filter by proposals deposited on by depositor
      --height int         Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help               help for proposals
      --indent             Add indent to JSON response
      --ledger             Use a connected Ledger device
      --limit int          pagination limit of proposals to query for (default 100)
      --node string        <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --page int           pagination page of proposals to to query for (default 1)
      --status string      (optional) filter proposals by proposal status, status: deposit_period/voting_period/passed/rejected
      --trust-node         Trust connected full node (don't verify proofs for responses)
      --voter string       (optional) filter by proposals voted on by voted
      
Example:
    stchaincli query gov proposals --depositor st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
    stchaincli query gov proposals --voter st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
    stchaincli query gov proposals --status (DepositPeriod|VotingPeriod|Passed|Rejected)
    stchaincli query gov proposals --page=2 --limit=100      
````

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov proposals --chain-id=test-chain-localnet
```

Output:
```shell
root@bfe6fc083b38:/stchaind# ./stchaincli query gov proposals --chain-id=test-chain-localnet
    - content:
        title: Param-Change Staking MaxValidators to 5
        description: This is a test to update MaxValidators to 5 in staking Module
        changes:
        - subspace: staking
          key: MaxValidators
          value: "5"
      id: 1
      proposal_status: 3
      final_tally_result:
        "yes": "383333332"
        abstain: "0"
        "no": "0"
        no_with_veto: "0"
      submit_time: 2021-07-19T15:38:08.619640056Z
      deposit_end_time: 2021-07-19T15:39:48.619640056Z
      total_deposit:
      - denom: ustos
        amount: "100010000"
      voting_start_time: 2021-07-19T15:38:23.789218262Z
      voting_end_time: 2021-07-19T15:40:03.789218262Z
    
    ...
    
    - content:
        title: Param-Change Staking MaxValidators to 100
        description: This is a test to update MaxValidators to 100 in staking Module
        changes:
        - subspace: staking
          key: MaxValidators
          value: "100"
      id: 7
      proposal_status: 3
      final_tally_result:
        "yes": "400000000"
        abstain: "0"
        "no": "0"
        no_with_veto: "0"
      submit_time: 2021-07-23T14:40:04.976927421Z
      deposit_end_time: 2021-07-23T14:41:44.976927421Z
      total_deposit:
      - denom: ustos
        amount: "100010000"
      voting_start_time: 2021-07-23T14:40:41.961523583Z
      voting_end_time: 2021-07-23T14:42:21.961523583Z
```

</details>

<br>

#### [`vote`](#vote)

Query details for a single vote on a proposal given its identifier.

```shell
Usage:
  stchaincli query gov vote <proposal-id> <voter-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for vote
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov vote 7 st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet
```
Output:
````shell
root@bfe6fc083b38:/stchaind# ./stchaincli query gov vote 7 st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=./node0/stchaincli --chain-id=test-chain-localnet
    proposal_id: 7
    voter: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
    option: 1
````

</details>

<br>

#### [`votes`](#votes)

Query vote details for a single proposal by its identifier.

```shell
Usage:
  stchaincli query gov votes <proposal-id> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for votes
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --limit int     pagination limit of votes to query for (default 100)
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --page int      pagination page of votes to to query for (default 1)
      --trust-node    Trust connected full node (don't verify proofs for response
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov votes 7 --chain-id=test-chain-localnet
```
Output:
```shell
root@bfe6fc083b38:/stchaind# ./stchaincli query gov votes 7 --chain-id=test-chain-localnet
    - proposal_id: 7
      voter: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      option: 1
    - proposal_id: 7
      voter: st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz
      option: 1
    - proposal_id: 7
      voter: st1kuhyf59qvukk8r5manky062d6c66utvytm7az6
      option: 1
    - proposal_id: 7
      voter: st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k
      option: 1
```

</details>

<br>

#### [`deposit`](#deposit)

Query details for a single proposal deposit on a proposal by its identifier.

```shell
Usage:
  stchaincli query gov deposit <proposal-id> <depositer-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for deposit
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```
<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov deposit 7 st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
```

Output:
````shell
root@00af23eab845:/stchaind# ./stchaincli query gov deposit 7 st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
proposal_id: 7
depositor: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
amount:
- denom: ustos
  amount: "100000000"
````

</details>

<br>

#### [`deposits`](#deposits)

Query details for all deposits on a proposal.

```shell
Usage:
  stchaincli query gov deposits <proposal-id> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for deposits
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query gov deposits 7 --chain-id=test-chain-localnet
```
Output:
````shell
root@00af23eab845:/stchaind# ./stchaincli query gov deposits 7 --chain-id=test-chain-localnet
    - proposal_id: 7
      depositor: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      amount:
      - denom: ustos
        amount: "100000000"
````

</details>

<br>

***

## `slashing` Module

### Transactions

#### -[`unjail`](#-unjail)

Unjail a jailed validator.

```shell
Usage:
  stchaincli tx slashing unjail [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for unjail
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx slashing unjail --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet --home=node0/stchaincli --keyring-backend=test
```

Output:
````shell
root@b392fc7b87fa:/stchaind# ./stchaincli tx slashing unjail --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet --home=node0/stchaincli --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"27","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgUnjail","value":{"address":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 911A6B5A76F28EFBCA9C5ABD687191DB9F4801419EC5B803565265E018AB0D99
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@b392fc7b87fa:/stchaind# ./stchaincli query tx 911A6B5A76F28EFBCA9C5ABD687191DB9F4801419EC5B803565265E018AB0D99 --chain-id=test-chain-localnet
    height: 3862
    txhash: 911A6B5A76F28EFBCA9C5ABD687191DB9F4801419EC5B803565265E018AB0D99
    codespace: slashing
    code: 4
    data: ""
    rawlog: 'validator not jailed; cannot be unjailed: failed to execute message; message index: 0'
    logs: []
    info: ""
    gaswanted: 200000
    gasused: 36880
    tx:
      msg:
      - address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          hKsEg037yslk0iRP+r6h8LpzGQn9qnpxlrODq+/VkOIL8+LSkYRfAlbCe/wMkjKiFvBoif
          Fmy0/XwZyqslI/EQ==
      memo: ""
    timestamp: "2021-07-24T03:41:57Z"
```

</details>

<br>

### Queries

#### [`signing-info`](#signing-info)

Use a validators' consensus public key to find the signing-info for that validator.

```shell
Usage:
  stchaincli query slashing signing-info <validator-conspub> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for signing-info
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query slashing signing-info stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc  --chain-id=test-chain-localnet
```
Output:
````shell
root@b392fc7b87fa:/stchaind# ./stchaincli query slashing signing-info stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc  --chain-id=test-chain-localnet
    address: stvalcons1sa58sznp26ftquypx994q2eurq6qy38tfm3rn3
    start_height: 0
    index_offset: 3874
    jailed_until: 1970-01-01T00:00:00Z
    tombstoned: false
    missed_blocks_counter: 0
````

</details>

<br>

#### [`slashing-params`](#slashing-params)

Query genesis parameters for the slashing module.

```shell
Usage:
  stchaincli query slashing params [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for params
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query slashing params --chain-id=test-chain-localnet
```
Output:
````shell
root@d209e2a7d6a3:/stchaind# ./stchaincli query slashing params --chain-id=test-chain-localnet
signed_blocks_window: 10000
min_signed_per_window: "0.500000000000000000"
downtime_jail_duration: 10m0s
slash_fraction_double_sign: "0.050000000000000000"
slash_fraction_downtime: "0.010000000000000000"
````

</details>

<br>

***

## `staking` Module

### Transactions

#### -[`delegate`](#-delegate)

Delegate an amount of liquid coins to a validator from your wallet.

```shell
Usage:
  stchaincli tx staking delegate <validator-addr> <amount> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for delegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx staking delegate stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k 1000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx staking delegate stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k 1000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"25","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgDelegate","value":{"delegator_address":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","validator_address":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k","amount":{"denom":"ustos","amount":"1000"}}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 1977A5421CBB956849D27AC46A0B7CED33CC156781384018DC4E6B295A6CFBB6
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 1977A5421CBB956849D27AC46A0B7CED33CC156781384018DC4E6B295A6CFBB6 --chain-id=test-chain-localnet
    height: 3829
    txhash: 1977A5421CBB956849D27AC46A0B7CED33CC156781384018DC4E6B295A6CFBB6
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"delegate","attributes":[{"key":"validator","value":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"},{"key":"amount","value":"1000"}]},{"type":"message","attributes":[{"key":"action","value":"delegate"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"module","value":"staking"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"amount","value":"1ustos"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: delegate
        attributes:
        - key: validator
          value: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
        - key: amount
          value: "1000"
      - type: message
        attributes:
        - key: action
          value: delegate
        - key: sender
          value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
        - key: module
          value: staking
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: transfer
        attributes:
        - key: recipient
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        - key: sender
          value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
        - key: amount
          value: 1ustos
    info: ""
    gaswanted: 200000
    gasused: 128108
    tx:
      msg:
      - delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
        amount:
          denom: ustos
          amount: "1000"
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          AMFz2UqB3DXptLpNPKfntEzUPlw948SQRFzm2yqyKhk/mQbE91dYUaGlkeIfDFjXFVRCBH
          fWsIgUSxb5c7Or0w==
      memo: ""
    timestamp: "2021-07-23T16:32:05Z"
```

</details>

<br>


#### -[`redelegate`](#-redelegate)

Redelegate an amount of illiquid staking tokens from one validator to another.

```shell
Usage:
  stchaincli tx staking redelegate <src-validator-addr> <dst-validator-addr> <amount> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for redelegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx staking redelegate stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa 1000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@0925fc80d268:/stchaind# ./stchaincli tx staking redelegate stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa 1000ustos --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    {"chain_id":"test-chain-localnet","account_number":"0","sequence":"26","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgBeginRedelegate","value":{"delegator_address":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda","validator_src_address":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k","validator_dst_address":"stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa","amount":{"denom":"ustos","amount":"1000"}}}],"memo":""}
    
    confirm transaction before signing and broadcasting [y/N]: y
    height: 0
    txhash: 84FB5E7F633576B55A5A6A7870324F03DF5604F8D08BCFA5DF4F838CFA90E003
    codespace: ""
    code: 0
    data: ""
    rawlog: '[]'
    logs: []
    info: ""
    gaswanted: 0
    gasused: 0
    tx: null
    timestamp: ""
````
Check this tx:
```shell
root@0925fc80d268:/stchaind# ./stchaincli query tx 84FB5E7F633576B55A5A6A7870324F03DF5604F8D08BCFA5DF4F838CFA90E003 --chain-id=test-chain-localnet
    height: 3839
    txhash: 84FB5E7F633576B55A5A6A7870324F03DF5604F8D08BCFA5DF4F838CFA90E003
    codespace: ""
    code: 0
    data: 0C089CC1DA880610B9EDA4AE02
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"begin_redelegate"},{"key":"module","value":"staking"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"redelegate","attributes":[{"key":"source_validator","value":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"},{"key":"destination_validator","value":"stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa"},{"key":"amount","value":"1000"},{"key":"completion_time","value":"2021-08-13T16:41:00Z"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: begin_redelegate
        - key: module
          value: staking
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: redelegate
        attributes:
        - key: source_validator
          value: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
        - key: destination_validator
          value: stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa
        - key: amount
          value: "1000"
        - key: completion_time
          value: "2021-08-13T16:41:00Z"
    info: ""
    gaswanted: 200000
    gasused: 160983
    tx:
      msg:
      - delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_src_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
        validator_dst_address: stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa
        amount:
          denom: ustos
          amount: "1000"
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          X5ld83k8SwQzidOf61rwBHmQ5yxAujEqskgi7Y5Dmh8ABAFBQAmZVQaaH3j8Vds9uZJTj2
          Ip2+DFYCOYc+S8bg==
      memo: ""
    timestamp: "2021-07-23T16:41:00Z"
```

</details>

<br>


#### -[`unbond`](#-unbond)

Unbond an amount of bonded shares from a validator.

```shell
Usage:
  stchaincli tx staking unbond <validator-addr> <amount> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for unbond
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx staking unbond stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u 10000ustos --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh --home=./node0/stchaincli --keyring-backend=test --chain-id=test-chain-localnet

```
Output:
````shell
root@828a08035407:/stchaind# ./stchaincli tx staking unbond stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u 10000ustos --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh --home=./node0/stchaincli --keyring-backend=test --chain-id=test-chain-localnet
{"chain_id":"test-chain-localnet","account_number":"0","sequence":"4","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgUndelegate","value":{"delegator_address":"st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh","validator_address":"stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u","amount":{"denom":"ustos","amount":"10000"}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 7E7FF7B80C8883FC945BE6EF6CB0A26DB3CE5927AB29D7380AC46C38790B927F
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
````
Check this tx:
```shell
root@828a08035407:/stchaind# ./stchaincli q tx 7E7FF7B80C8883FC945BE6EF6CB0A26DB3CE5927AB29D7380AC46C38790B927F --chain-id=test-chain-localnet
height: 494
txhash: 7E7FF7B80C8883FC945BE6EF6CB0A26DB3CE5927AB29D7380AC46C38790B927F
codespace: ""
code: 0
data: 0C08DBEFC9890610DFE6E2C701
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"begin_unbonding"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"sender","value":"st1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3fkaac2"},{"key":"module","value":"staking"},{"key":"sender","value":"st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh"},{"key":"sender","value":"st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz"},{"key":"amount","value":"114289636599ustos"},{"key":"recipient","value":"st1tygms3xhhs3yv487phx3dw4a95jn7t7lakpvw7"},{"key":"sender","value":"st1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3fkaac2"},{"key":"amount","value":"10000ustos"}]},{"type":"unbond","attributes":[{"key":"validator","value":"stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u"},{"key":"amount","value":"10000"},{"key":"completion_time","value":"2021-09-03T19:30:35Z"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: begin_unbonding
    - key: sender
      value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
    - key: sender
      value: st1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3fkaac2
    - key: module
      value: staking
    - key: sender
      value: st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
  - type: transfer
    attributes:
    - key: recipient
      value: st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
    - key: sender
      value: st1jv65s3grqf6v6jl3dp4t6c9t9rk99cd8mjswgz
    - key: amount
      value: 114289636599ustos
    - key: recipient
      value: st1tygms3xhhs3yv487phx3dw4a95jn7t7lakpvw7
    - key: sender
      value: st1fl48vsnmsdzcv85q5d2q4z5ajdha8yu3fkaac2
    - key: amount
      value: 10000ustos
  - type: unbond
    attributes:
    - key: validator
      value: stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u
    - key: amount
      value: "10000"
    - key: completion_time
      value: "2021-09-03T19:30:35Z"
info: ""
gaswanted: 200000
gasused: 144439
tx:
  msg:
  - delegator_address: st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
    validator_address: stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u
    amount:
      denom: ustos
      amount: "10000"
  fee:
    amount: []
    gas: 200000
  signatures:
  - |
    pubkey: stpub1addwnpepqtna4u79eay5ka9q8k44k9ljau9ryuw3y2vxvcw9xumvjd39csht6xfg3cx
    signature: !!binary |
      KsFQsNgdAm4yP5it2NtI6BPpu+aXPzFhsWzWD2BWnGs0f2oCg/jYFHi0A2AGVV/CgPJS5e
      5W+U41bnftCJl5bg==
  memo: ""
timestamp: "2021-08-13T19:30:35Z"
```

</details>

<br>

#### -[`create-validator`](#-create-validator)

Create new validator initialized with a self-delegation to it.

```shell
Usage:
  stchaincli tx staking create-validator [flags]

Flags:
  -a, --account-number uint                 The account number of the signing account (offline mode only)
      --amount string                       Amount of coins to bond
  -b, --broadcast-mode string               Transaction broadcasting mode (sync|async|block) (default "sync")
      --commission-max-change-rate string   The maximum commission change rate percentage (per day)
      --commission-max-rate string          The maximum commission rate percentage
      --commission-rate string              The initial commission rate percentage
      --details string                      The validator's (optional) details
      --dry-run                             ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                         Fees to pay along with transaction; eg: 10uatom
      --from string                         Name or address of private key with which to sign
      --gas string                          gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float                adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string                   Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                       Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                                help for create-validator
      --identity string                     The optional identity signature (ex. UPort or Keybase)
      --indent                              Add indent to JSON response
      --ip string                           The node's public IP. It takes effect only when used in combination with --generate-only
      --keyring-backend string              Select keyring's backend (os|file|test) (default "os")
      --ledger                              Use a connected Ledger device
      --memo string                         Memo to send along with transaction
      --min-self-delegation string          The minimum self delegation required on the validator
      --moniker string                      The validator's name
      --node string                         <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-id string                      The node's ID
      --pubkey string                       The Bech32 encoded PubKey of the validator
      --security-contact string             The validator's (optional) security contact email
  -s, --sequence uint                       The sequence number of the signing account (offline mode only)
      --trust-node                          Trust connected full node (don't verify proofs for responses) (default true)
      --website string                      The validator's (optional) website
  -y, --yes                                 Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx staking create-validator --amount=100000000ustos --pubkey=stvalconspub1zcjduepq6h2yq5fgtx4c86jhk6r568shy725q833hr02dkfcfhsu30zvjuksr4cdwl --moniker="node4" --home=node4/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --commission-rate=0.10 --commission-max-rate=0.20 --commission-max-change-rate=0.01 --min-self-delegation=1000000 --from=st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
```
Output:
````shell
root@8a42eef6074a:/stchaind# ./stchaincli tx staking create-validator --amount=100000000ustos --pubkey=stvalconspub1zcjduepq6h2yq5fgtx4c86jhk6r568shy725q833hr02dkfcfhsu30zvjuksr4cdwl --moniker="node4" --home=node4/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --commission-rate=0.10 --commission-max-rate=0.20 --commission-max-change-rate=0.01 --min-self-delegation=1000000 --from=st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
{"chain_id":"test-chain-localnet","account_number":"10","sequence":"0","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgCreateValidator","value":{"description":{"moniker":"node4","identity":"","website":"","security_contact":"","details":""},"commission":{"rate":"0.100000000000000000","max_rate":"0.200000000000000000","max_change_rate":"0.010000000000000000"},"min_self_delegation":"1000000","delegator_address":"st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76","validator_address":"stvaloper15xlpwafgnvvs5hdk8938dp2ve6cjmy4v09ulz3","pubkey":"stvalconspub1zcjduepq6h2yq5fgtx4c86jhk6r568shy725q833hr02dkfcfhsu30zvjuksr4cdwl","value":{"denom":"ustos","amount":"100000000"}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D0521584DC410863B6662C6531C03B3B4C9E0E2B278FD238DD42EA0BBBCC42D3
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```
````
Check this tx:
```shell
root@8a42eef6074a:/stchaind# ./stchaincli q tx D0521584DC410863B6662C6531C03B3B4C9E0E2B278FD238DD42EA0BBBCC42D3 --chain-id=test-chain-localnet
height: 939
txhash: D0521584DC410863B6662C6531C03B3B4C9E0E2B278FD238DD42EA0BBBCC42D3
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_validator","attributes":[{"key":"validator","value":"stvaloper15xlpwafgnvvs5hdk8938dp2ve6cjmy4v09ulz3"},{"key":"amount","value":"100000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_validator"},{"key":"module","value":"staking"},{"key":"sender","value":"st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76"}]}]}]'
logs:
- msgindex: 0
log: ""
events:
- type: create_validator
attributes:
- key: validator
value: stvaloper15xlpwafgnvvs5hdk8938dp2ve6cjmy4v09ulz3
- key: amount
value: "100000000"
- type: message
attributes:
- key: action
value: create_validator
- key: module
value: staking
- key: sender
value: st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
info: ""
gaswanted: 200000
gasused: 130097
tx:
msg:
- |
description:
moniker: node4
identity: ""
website: ""
security_contact: ""
details: ""
commission:
rate: "0.100000000000000000"
max_rate: "0.200000000000000000"
max_change_rate: "0.010000000000000000"
minselfdelegation: "1000000"
delegatoraddress: st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
validatoraddress: stvaloper15xlpwafgnvvs5hdk8938dp2ve6cjmy4v09ulz3
pubkey: stvalconspub1zcjduepq6h2yq5fgtx4c86jhk6r568shy725q833hr02dkfcfhsu30zvjuksr4cdwl
value:
denom: ustos
amount: "100000000"
fee:
amount: []
gas: 200000
signatures:
- |
pubkey: stpub1addwnpepqw5krpt8kfhw99k2sa0fzqfc783j343uxn4tfch5xf8vgh35kxkkc6836ht
signature: !!binary |
CJq8JzacO1LQojGztGDuHKHfJH5Q07uRD3XA6jcdkt5goU5GoFpn4ccEBzwxj0pFP2KN59
bF+bC/+2HnGOLYbw==
memo: ""
timestamp: "2021-08-12T13:10:00Z"
```

</details>

<br>


#### -[`edit-validator`](#-edit-validator)

Edit an existing validator account.

```shell
UUsage:
  stchaincli tx staking edit-validator [flags]

Flags:
  -a, --account-number uint          The account number of the signing account (offline mode only)
  -b, --broadcast-mode string        Transaction broadcasting mode (sync|async|block) (default "sync")
      --commission-rate string       The new commission rate percentage
      --details string               The validator's (optional) details (default "[do-not-modify]")
      --dry-run                      ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                  Fees to pay along with transaction; eg: 10uatom
      --from string                  Name or address of private key with which to sign
      --gas string                   gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float         adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string            Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                         help for edit-validator
      --identity string              The (optional) identity signature (ex. UPort or Keybase) (default "[do-not-modify]")
      --indent                       Add indent to JSON response
      --keyring-backend string       Select keyring's backend (os|file|test) (default "os")
      --ledger                       Use a connected Ledger device
      --memo string                  Memo to send along with transaction
      --min-self-delegation string   The minimum self delegation required on the validator
      --moniker string               The validator's name (default "[do-not-modify]")
      --node string                  <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --security-contact string      The validator's (optional) security contact email (default "[do-not-modify]")
  -s, --sequence uint                The sequence number of the signing account (offline mode only)
      --trust-node                   Trust connected full node (don't verify proofs for responses) (default true)
      --website string               The validator's (optional) website (default "[do-not-modify]")
  -y, --yes                          Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx staking edit-validator  --home=node1/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --min-self-delegation=100 --from=st1gamc7ajhzukp08nle9z9asyfx4u4dlz5xpfu7e --memo="Change 'min-self-delegation' from 1 to 100"
```

Output:
```shell
root@8d105be2e4e9:/stchaind# ./stchaincli tx staking edit-validator  --home=node1/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --min-self-delegation=100 --from=st1gamc7ajhzukp08nle9z9asyfx4u4dlz5xpfu7e --memo="Change 'min-self-delegation' from 1 to 100"
{"chain_id":"test-chain-localnet","account_number":"1","sequence":"1","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"cosmos-sdk/MsgEditValidator","value":{"description":{"moniker":"[do-not-modify]","identity":"[do-not-modify]","website":"[do-not-modify]","security_contact":"[do-not-modify]","details":"[do-not-modify]"},"address":"stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj","commission_rate":null,"min_self_delegation":"100"}}],"memo":"Change 'min-self-delegation' from 1 to 100"}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 13CC85397AC6715830E027F7477480FA72377306BD529886BB8E6607FFC243E7
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@8d105be2e4e9:/stchaind# ./stchaincli query tx 13CC85397AC6715830E027F7477480FA72377306BD529886BB8E6607FFC243E7 --chain-id=test-chain-localnet
height: 1730
txhash: 13CC85397AC6715830E027F7477480FA72377306BD529886BB8E6607FFC243E7
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"edit_validator","attributes":[{"key":"commission_rate","value":"rate: 0.100000000000000000, maxRate: 0.200000000000000000, maxChangeRate: 0.010000000000000000, updateTime: 2021-08-05 16:04:04.250912364 +0000 UTC"},{"key":"min_self_delegation","value":"100"}]},{"type":"message","attributes":[{"key":"action","value":"edit_validator"},{"key":"module","value":"staking"},{"key":"sender","value":"stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: edit_validator
    attributes:
    - key: commission_rate
      value: 'rate: 0.100000000000000000, maxRate: 0.200000000000000000, maxChangeRate: 0.010000000000000000, updateTime: 2021-08-05 16:04:04.250912364 +0000 UTC'
    - key: min_self_delegation
      value: "100"
  - type: message
    attributes:
    - key: action
      value: edit_validator
    - key: module
      value: staking
    - key: sender
      value: stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj
info: ""
gaswanted: 200000
gasused: 44865
tx:
  msg:
  - description:
      moniker: '[do-not-modify]'
      identity: '[do-not-modify]'
      website: '[do-not-modify]'
      security_contact: '[do-not-modify]'
      details: '[do-not-modify]'
    address: stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj
    commission_rate: null
    min_self_delegation: "100"
  fee:
    amount: []
    gas: 200000
  signatures:
  - |
    pubkey: stpub1addwnpepqwruz4tmqnxkxsyc8exv9cnk9nj80cwema9vpp8pc7xauh6esfeuc5jm3hh
    signature: !!binary |
      vm3yPn7bEADofuVBK2i1h7rg1hTUudkZsVwro5qN5Wx+Z2CtT84mmbadMlhgC+UWdXcoVT
      uGuwf+asXy0P6bpg==
  memo: Change 'min-self-delegation' from 1 to 100
timestamp: "2021-08-12T18:24:30Z"
```

</details>

<br>


### Queries


#### [`delegation`](#delegation)

Query a delegation based on delegator address and validator address.

```shell
Usage:
  stchaincli query staking delegation <delegator-addr> <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for delegation
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking delegation st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet
```
Output:
````shell
root@1f8c308d6db8:/stchaind# ./stchaincli query staking delegation st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet
    delegation:
      delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      shares: "100000000.000000000000000000"
    balance:
      denom: ustos
      amount: "100000000"
````

</details>

<br>

#### [`delegations`](#delegations)

Query delegations for an individual delegator on all validators.

```shell
Usage:
  stchaincli query staking delegations <delegator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for delegations
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking delegations st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
```
Output:
````shell
root@1f8c308d6db8:/stchaind# ./stchaincli query staking delegations st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
    - delegation:
        delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa
        shares: "1000.000000000000000000"
      balance:
        denom: ustos
        amount: "1000"
    - delegation:
        delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
        shares: "100000000.000000000000000000"
      balance:
        denom: ustos
        amount: "100000000"
````

</details>

<br>

#### [`delegations-to`](#delegations-to)

Query all delegations made to one validator.

```shell
Usage:
  stchaincli query staking delegations-to <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for delegations-to
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking delegations-to stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
```
Output:
````shell
root@ubuntu:/stratos-chain/build$ ./stchaincli query staking delegations-to stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
- delegation:
    delegator_address: st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2
    validator_address: stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
    shares: "500000000000.000000000000000000"
  balance:
    denom: ustos
    amount: "500000000000"
````

</details>

<br>


#### [`unbonding-delegations`](#unbonding-delegations)

Query unbonding delegations for an individual delegator.

```shell
Usage:
  stchaincli query staking unbonding-delegations <delegator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for unbonding-delegations
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli q staking unbonding-delegations st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 --home=./node/stchaincli --chain-id=test-chain
```
Output:
````shell
root@ubuntu:/stratos-chain/build$ ./stchaincli q staking unbonding-delegations st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 --home=./node/stchaincli --chain-id=test-chain
- delegator_address: st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2
  validator_address: stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
  entries:
  - creation_height: 5805
    completion_time: 2021-08-30T19:53:31.144199109Z
    initial_balance: "10000"
    balance: "10000"
````

</details>

<br>

#### [`unbonding-delegation`](#unbonding-delegation)

Query unbonding delegations for an individual delegator on an individual validator.

```shell
Usage:
  stchaincli query staking unbonding-delegation <delegator-addr> <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for unbonding-delegation
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```
```diff
- Note: 

The Cosmos SDK has reported a bug on this query command.
return cliCtx.PrintOutput(types.MustUnmarshalUBD(cdc, res))    // Line #383 in 'github.com/cosmos/cosmos-sdk/blob/v0.39.2/x/staking/client/cli/query.go'  
This line must execute unmarshalJSON not MustUnmarshalUBD.
```
Please refer to [here](https://github.com/terra-money/core/issues/469) and [here](https://github.com/cosmos/cosmos-sdk/commit/30550257a72170c716a22d915c1f9b8083ba203d) for more details.


<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli q staking unbonding-delegation st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --home=./node/stchaincli --chain-id=test-chain
```
Output:
````shell
root@ubuntu:/stratos-chain/build$ ./stchaincli q staking unbonding-delegation st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --home=./node/stchaincli --chain-id=test-chain
panic: Bytes left over in UnmarshalBinaryLengthPrefixed, should read 123 more bytes but have 327

goroutine 1 [running]:
github.com/cosmos/cosmos-sdk/x/staking/types.MustUnmarshalUBD(0xc000b99dc0, 0xc0000e4160, 0x148, 0x14a, 0x0, 0x0, 0x0, 0x0, 0x0, 0x0, ...)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/cosmos/cosmos-sdk/x/staking/types/delegation.go:175 +0x170
github.com/cosmos/cosmos-sdk/x/staking/client/cli.GetCmdQueryUnbondingDelegation.func1(0xc000e882c0, 0xc000ea6e40, 0x2, 0x4, 0x0, 0x0)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/cosmos/cosmos-sdk/x/staking/client/cli/query.go:383 +0x405
github.com/spf13/cobra.(*Command).execute(0xc000e882c0, 0xc000ea6e00, 0x4, 0x4, 0xc000e882c0, 0xc000ea6e00)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/spf13/cobra/command.go:842 +0x47c
github.com/spf13/cobra.(*Command).ExecuteC(0xc0001798c0, 0x8ba405, 0xc0001798c0, 0x115bf25)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/spf13/cobra/command.go:950 +0x375
github.com/spf13/cobra.(*Command).Execute(...)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/spf13/cobra/command.go:887
github.com/tendermint/tendermint/libs/cli.Executor.Execute(0xc0001798c0, 0x135fc38, 0x2, 0xc000e513c0)
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/vendor/github.com/tendermint/tendermint/libs/cli/setup.go:89 +0x3c
main.main()
        /mnt/hgfs/code/multinode_dev/allow-ed25519-gas/stratos-chain/cmd/stchaincli/main.go:75 +0x34e
````

</details>

<br>

#### [`unbonding-delegations-from`](#unbonding-delegations-from)

Query all unbonding delegatations from a validator.

```shell
Usage:
  stchaincli query staking unbonding-delegations-from <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for unbonding-delegations-from
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking unbonding-delegations-from stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
```
Output:
```shell
root@ubuntu:/stratos-chain/build$ ./stchaincli query staking unbonding-delegations-from stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
- delegator_address: st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2
  validator_address: stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
  entries:
  - creation_height: 5805
    completion_time: 2021-08-30T19:53:31.144199109Z
    initial_balance: "10000"
    balance: "10000"
```

</details>

<br>

#### [`redelegation`](#redelegation)

Query a redelegation record based on delegator and a source and destination validator address.

```shell
Usage:
  stchaincli query staking redelegation <delegator-addr> <src-validator-addr> <dst-validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for redelegation
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking redelegation st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq  --chain-id=test-chain-localnet
```
Output:
````shell
root@dce8633ec71c:/stchaind# ./stchaincli query staking redelegation st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq  --chain-id=test-chain-localnet
- redelegation:
    delegator_address: st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
    validator_src_address: stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj
    validator_dst_address: stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq
    entries: []
  entries:
  - redelegationentry:
      creation_height: 1909
      completion_time: 2021-09-02T19:33:26.890343914Z
      initial_balance: "10000"
      shares_dst: "10000.000000000000000000"
    balance: "10000"
````

</details>

<br>


#### [`redelegations`](#redelegations)

Query all redelegations records for one delegator.

```shell
Usage:
  stchaincli query staking redelegations <delegator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for redelegations
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking redelegations st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 --chain-id=test-chain-localnet
```
Output:
````shell
root@dce8633ec71c:/stchaind# ./stchaincli query staking redelegations st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 --chain-id=test-chain-localnet
- redelegation:
    delegator_address: st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
    validator_src_address: stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj
    validator_dst_address: stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq
    entries: []
  entries:
  - redelegationentry:
      creation_height: 1909
      completion_time: 2021-09-02T19:33:26.890343914Z
      initial_balance: "10000"
      shares_dst: "10000.000000000000000000"
    balance: "10000"
````

</details>

<br>

#### [`redelegations-from`](#redelegations-from)

Query all unbonding delegatations from a validator.

```shell
Usage:
  stchaincli query staking unbonding-delegations-from <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for unbonding-delegations-from
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking unbonding-delegations-from stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
```
Output:
````shell
root@ubuntu:/stratos-chain/build$ ./stchaincli query staking unbonding-delegations-from stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p --chain-id=test-chain
- delegator_address: st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2
  validator_address: stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
  entries:
  - creation_height: 5805
    completion_time: 2021-08-30T19:53:31.144199109Z
    initial_balance: "10000"
    balance: "10000"
````

</details>

<br>

#### [`historical-info`](#historical-info)

Query historical info at given height.

```shell
Usage:
  stchaincli query staking historical-info <height> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for historical-info
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

```shell
- Note: 
- The response of `historical-info` is depended on the `skating` parameter `HistoricalEntries`. If `HistoricalEntries` is "0", the response will always be

ERROR: no historical info found
```
When the `skating` params are the following, for example

```shell
root@ubuntu:/stratos-chain$ ./build/stchaincli q staking params --trust-node
unbonding_time: 504h0m0s
max_validators: 100
max_entries: 7
historical_entries: 0
bond_denom: ustos
```

Query command:
```shell
./stchaincli query staking historical-info 6733 --chain-id=test-chain
```
Output:
````shell
root@ubuntu:/stratos-chain/build$ ./stchaincli query staking historical-info 6733 --chain-id=test-chain
header:
  version:
    block: 10
    app: 0
    xxx_nounkeyedliteral: {}
    xxx_unrecognized: []
    xxx_sizecache: 0
  chainid: test-chain
  height: 6733
  time: 2021-08-10T20:22:03.873954276Z
  lastblockid:
    hash:
    - 114
    - 239
    - 25
    - 44
    - 155
    - 111
    - 75
    - 96
    - 33
    - 199
    - 140
    - 248
    - 226
    - 120
    - 4
    - 236
    - 97
    - 209
    - 111
    - 121
    - 228
    - 136
    - 101
    - 90
    - 39
    - 64
    - 14
    - 236
    - 219
    - 186
    - 88
    - 39
    partsheader:
      total: 1
      hash:
      - 169
      - 220
      - 192
      - 255
      - 35
      - 244
      - 180
      - 251
      - 127
      - 206
      - 77
      - 60
      - 12
      - 152
      - 85
      - 8
      - 254
      - 190
      - 83
      - 127
      - 247
      - 117
      - 84
      - 210
      - 114
      - 15
      - 47
      - 93
      - 15
      - 148
      - 68
      - 114
      xxx_nounkeyedliteral: {}
      xxx_unrecognized: []
      xxx_sizecache: 0
    xxx_nounkeyedliteral: {}
    xxx_unrecognized: []
    xxx_sizecache: 0
  lastcommithash:
  - 46
  - 234
  - 204
  - 0
  - 199
  - 235
  - 16
  - 141
  - 73
  - 96
  - 199
  - 38
  - 137
  - 118
  - 161
  - 131
  - 80
  - 27
  - 27
  - 185
  - 224
  - 222
  - 97
  - 26
  - 108
  - 243
  - 203
  - 223
  - 52
  - 131
  - 227
  - 237
  datahash: []
  validatorshash:
  - 70
  - 218
  - 149
  - 103
  - 42
  - 219
  - 176
  - 153
  - 48
  - 82
  - 25
  - 251
  - 28
  - 43
  - 74
  - 7
  - 165
  - 54
  - 152
  - 79
  - 148
  - 185
  - 253
  - 128
  - 13
  - 224
  - 227
  - 33
  - 110
  - 211
  - 117
  - 229
  nextvalidatorshash:
  - 70
  - 218
  - 149
  - 103
  - 42
  - 219
  - 176
  - 153
  - 48
  - 82
  - 25
  - 251
  - 28
  - 43
  - 74
  - 7
  - 165
  - 54
  - 152
  - 79
  - 148
  - 185
  - 253
  - 128
  - 13
  - 224
  - 227
  - 33
  - 110
  - 211
  - 117
  - 229
  consensushash:
  - 4
  - 128
  - 145
  - 188
  - 125
  - 220
  - 40
  - 63
  - 119
  - 191
  - 191
  - 145
  - 215
  - 60
  - 68
  - 218
  - 88
  - 195
  - 223
  - 138
  - 156
  - 188
  - 134
  - 116
  - 5
  - 216
  - 183
  - 243
  - 218
  - 173
  - 162
  - 47
  apphash:
  - 46
  - 20
  - 193
  - 1
  - 170
  - 161
  - 0
  - 204
  - 249
  - 168
  - 178
  - 167
  - 87
  - 14
  - 107
  - 64
  - 155
  - 43
  - 194
  - 91
  - 34
  - 248
  - 227
  - 165
  - 102
  - 24
  - 122
  - 139
  - 225
  - 10
  - 33
  - 241
  lastresultshash: []
  evidencehash: []
  proposeraddress:
  - 56
  - 221
  - 57
  - 184
  - 224
  - 40
  - 193
  - 131
  - 153
  - 178
  - 27
  - 216
  - 206
  - 120
  - 180
  - 51
  - 211
  - 182
  - 28
  - 13
  xxx_nounkeyedliteral: {}
  xxx_unrecognized: []
  xxx_sizecache: 0
valset:
- |
  operatoraddress: stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
  conspubkey: stvalconspub1zcjduepq2p4cvt0dgzsjlzjvnk8ux83a53wcqlmtnedrrl0q9nwxas5v6kes60nvlu
  jailed: false
  status: 2
  tokens: "500000010000"
  delegatorshares: "500000010000.000000000000000000"
  description:
    moniker: node
    identity: ""
    website: ""
    security_contact: ""
    details: ""
  unbondingheight: 0
  unbondingcompletiontime: 1970-01-01T00:00:00Z
  commission:
    commission_rates:
      rate: "0.100000000000000000"
      max_rate: "0.200000000000000000"
      max_change_rate: "0.010000000000000000"
    update_time: 2021-08-05T19:50:36.933902279Z
  minselfdelegation: "1"
````

</details>

<br>


#### [`pool`](#pool)

Query values for amounts stored in the staking pool.

```shell
Usage:
  stchaincli query staking pool [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for pool
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking pool --chain-id=test-chain-localnet
```
Output:
````shell
root@3832eaaa3ca6:/stchaind# ./stchaincli query staking pool --chain-id=test-chain-localnet
    not_bonded_tokens: "181513332"
    bonded_tokens: "400001000"

````

</details>

<br>

#### [`staking-params`](#staking-params)

Query values set as staking parameters.

```shell
Usage:
  stchaincli query staking params [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for params
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking params --chain-id=test-chain-localnet
```
Output:
````shell
root@b392fc7b87fa:/stchaind# ./stchaincli query staking params --chain-id=test-chain-localnet
    unbonding_time: 504h0m0s
    max_validators: 100
    max_entries: 7
    historical_entries: 0
    bond_denom: ustos
````

</details>

<br>


#### [`validator`](#validator)

Query details about an individual validator

```shell
Usage:
  stchaincli query staking validator <validator-addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for validator
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")


```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking validator stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet
```
Output:
````shell
root@3832eaaa3ca6:/stchaind# ./stchaincli query staking validator stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain-localnet
- |
  operatoraddress: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
  conspubkey: stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc
  jailed: false
  status: 2
  tokens: "100000000"
  delegatorshares: "100000000.000000000000000000"
  description:
    moniker: node0
    identity: ""
    website: ""
    security_contact: ""
    details: ""
  unbondingheight: 0
  unbondingcompletiontime: 1970-01-01T00:00:00Z
  commission:
    commission_rates:
      rate: "0.100000000000000000"
      max_rate: "0.200000000000000000"
      max_change_rate: "0.010000000000000000"
    update_time: 2021-06-30T15:20:12.852765697Z
  minselfdelegation: "1"
````

</details>

<br>

#### [`validators`](#validators)

Query values for amounts stored in the staking pool.

```shell
Usage:
  stchaincli query staking validators [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for validators
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query staking validators --chain-id=test-chain-localnet
```
Output:
```shell
root@af05e6bced84:/stchaind# ./stchaincli query staking validators --chain-id=test-chain-localnet
    - |
      operatoraddress: stvaloper1gtw399h9vfnekqsz3dg4n6mj0qgdpnh30x66xa
      conspubkey: stvalconspub1zcjduepqy4rzfu0jmefeh5cfmrjrfs57h2yleruhp3vkmsxa2qu4ux65xz4s3j6me8
      jailed: false
      status: 2
      tokens: "100000000"
      delegatorshares: "100000000.000000000000000000"
      description:
        moniker: node3
        identity: ""
        website: ""
        security_contact: ""
        details: ""
      unbondingheight: 0
      unbondingcompletiontime: 1970-01-01T00:00:00Z
      commission:
        commission_rates:
          rate: "0.100000000000000000"
          max_rate: "0.200000000000000000"
          max_change_rate: "0.010000000000000000"
        update_time: 2021-06-30T15:20:12.852765697Z
      minselfdelegation: "1"
    - |
      operatoraddress: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      conspubkey: stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc
      jailed: false
      status: 2
      tokens: "100000000"
      delegatorshares: "100000000.000000000000000000"
      description:
        moniker: node0
        identity: ""
        website: ""
        security_contact: ""
        details: ""
      unbondingheight: 0
      unbondingcompletiontime: 1970-01-01T00:00:00Z
      commission:
        commission_rates:
          rate: "0.100000000000000000"
          max_rate: "0.200000000000000000"
          max_change_rate: "0.010000000000000000"
        update_time: 2021-06-30T15:20:12.852765697Z
      minselfdelegation: "1"
    - |
      operatoraddress: stvaloper1kuhyf59qvukk8r5manky062d6c66utvyuhha73
      conspubkey: stvalconspub1zcjduepq00dtcmtnxjmqugvlzmyc8ddrwu2mqskd077y5wkxqgfyk365xzlsm9vete
      jailed: false
      status: 2
      tokens: "100000000"
      delegatorshares: "100000000.000000000000000000"
      description:
        moniker: node2
        identity: ""
        website: ""
        security_contact: ""
        details: ""
      unbondingheight: 0
      unbondingcompletiontime: 1970-01-01T00:00:00Z
      commission:
        commission_rates:
          rate: "0.100000000000000000"
          max_rate: "0.200000000000000000"
          max_change_rate: "0.010000000000000000"
        update_time: 2021-06-30T15:20:12.852765697Z
      minselfdelegation: "1"
    - |
      operatoraddress: stvaloper1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggelgy5f
      conspubkey: stvalconspub1zcjduepq7f8w4wt0vm7vr9xz6k8w5kraqqhrd3q9hp8vq8l0cgr5hw0tdnaqk4khxz
      jailed: false
      status: 2
      tokens: "100000000"
      delegatorshares: "100000000.000000000000000000"
      description:
        moniker: node1
        identity: ""
        website: ""
        security_contact: ""
        details: ""
      unbondingheight: 0
      unbondingcompletiontime: 1970-01-01T00:00:00Z
      commission:
        commission_rates:
          rate: "0.100000000000000000"
          max_rate: "0.200000000000000000"
          max_change_rate: "0.010000000000000000"
        update_time: 2021-06-30T15:20:12.852765697Z
      minselfdelegation: "1"
```
</details>

<br>

***

<!--
## `Register` Module

### Transactions

#### -[`create-resource-node`](#-create-resource-node)

Create a new resource node

```shell
Usage:
  stchaincli tx register create-resource-node [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for delegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"440467"},"msgs":[{"type":"register/MsgCreateResourceNode","value":{"network_id":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-resource4","identity":"","website":"","security_contact":"","details":""},"node_type":"1: computation"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3 --trust-node
height: 6
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"pub_key","value":"eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_resource_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: pub_key
      value: eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_resource_node
    - key: module
      value: register
info: ""
gaswanted: 440467
gasused: 438155
tx:
  msg:
  - network_id: sds://resourcenode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-resource4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: '1: computation'
  fee:
    amount: []
    gas: 440467
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      T1QrJ9VfhDjud3tu8Ql4ge/6CdOJAY2s4LpVoUVo5E5reNaEGBCwsBbKXH1qvKnAXV6mVl
      yAXKQ5BqT7DCEqxQ==
  memo: ""
timestamp: "2021-09-21T18:04:31Z"
```

Check if the new resource node in the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "14",
    "result": [
        {
            "network_id": "sds://resourcenode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resource4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "1: computation",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
    ...
      ]
}
```

</details>

<br>

#### -[`update-resource-node`](#-update-resource-node)

Update a resource node info

```shell
Usage:
  stchaincli tx register update-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-resource-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-type int             The value of node_type is determined by the three node types('storage', 'database'', and 'computation') and their arbitrary combinations.
                                  Suppose, we define:
                                        computation     = 1,
                                        database        = 2,
                                        storage         = 4,
                                  Then, their combinations:
                                        computation && database                         = 1 + 2 = 3,
                                        computation && storage                          = 1 + 4 = 5,
                                        database && storage                             = 2 + 4 = 6,
                                        computation && database && storage              = 1 + 2 + 4 = 7,
                                  As a result, the value of node_type should be one of the following digits:
                                        1:  "computation",
                                        2:  "database",
                                        3:  "computation/database",
                                        4:  "storage",
                                        5:  "computation/storage",
                                        6:  "database/storage",
                                        7:  "computation/database/storage"
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=7 --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"355375"},"msgs":[{"type":"register/MsgUpdateResourceNode","value":{"network_id":"sds://resourceNode1","description":{"moniker":"sds-resourceNode4","identity":"","website":"","security_contact":"","details":""},"node_type":"7","network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: "" 
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7 --trust-node
height: 338
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_resource_node"},{"key":"module","value":"register"}]},{"type":"update_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_resource_node
    - key: module
      value: register
  - type: update_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 355375
gasused: 354093
tx:
  msg:
  - network_id: sds://resourceNode1
    description:
      moniker: sds-resourceNode4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: "7"
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 355375
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      0WxDQ9a1CowrgSwjUHw9aVLResnfAyJ2Rn7f/VbeLXQjgaOh5qwuMkiYvHHtlljwdcrJj3
      R0zeOKoxNRVbOrLw==
  memo: ""
timestamp: "2021-09-21T19:47:44Z"
```

Check if the new resource node info has been modified using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "363",
    "result": [
        {
            "network_id": "sds://resourceNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resourceNode4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "7",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
        ...
      ]
}
```

</details>

<br>


#### -[`remove-resource-node`](#-remove-resource-node)

remove a resource node

```shell
Usage:
  stchaincli tx register remove-resource-node <resource_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-resource-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"345418"},"msgs":[{"type":"register/MsgRemoveResourceNode","value":{"resource_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1 --trust-node
height: 801
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: 0C08B8ABAA8A061094A9A7EE01
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_resource_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-38568376"},{"key":"unbonding_mature_time","value":"2021-09-21T22:32:24-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_resource_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-38568376"
    - key: unbonding_mature_time
      value: "2021-09-21T22:32:24-04:00"
info: ""
gaswanted: 345418
gasused: 344226
tx:
  msg:
  - resource_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 345418
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZKyB9BFHP+6eyOmZ5rKOwvEd/+zpDnlH80iQfp4SPhBdgUcJnjf3KIYfGjKQL/taylCTcF
      I54k9yuZy4j1s+bQ==
  memo: ""
timestamp: "2021-09-22T02:32:05Z"

```

Check if the resource node has been removed from the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
  "height": "832",
  "result": [
    {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode2",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
      },
      "suspend": false,
      "status": 2,
      "tokens": "200000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode2",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode3",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Agogj/9LY3N9ZGRg+rkjMQgTRaJ6u7apKePI6TCX8NUY"
      },
      "suspend": false,
      "status": 2,
      "tokens": "30000000000",
      "owner_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "description": {
        "moniker": "sds://resourceNode3",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "4",
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```

</details>

<br>


#### -[`create-indexing-node`](#-create-indexing-node)

Create a new indexing node

```shell
Usage:
  stchaincli tx register create-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for create-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --pubkey string             The Bech32 encoded PubKey of the node
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"429140"},"msgs":[{"type":"register/MsgCreateIndexingNode","value":{"network_id":"sds://newIndexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-newIndexingNode1","identity":"","website":"","security_contact":"","details":""}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D --trust-node
height: 6
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_indexing_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_indexing_node
    - key: module
      value: register
info: ""
gaswanted: 429140
gasused: 426918
tx:
  msg:
  - network_id: sds://newIndexingNode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-newIndexingNode1
      identity: ""
      website: ""
      security_contact: ""
      details: ""
  fee:
    amount: []
    gas: 429140
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZPhZ0OOf8jr/8EwenTcRUO2S2h3D+EcBOpq5te/0cgF+xnA6snUYqqumubU/ycAqHzFUpN
      wM0lGrBlMZQaM+qQ==
  memo: ""
timestamp: "2021-09-22T13:16:42Z"
```

</details>

#### -[`indexing_node_reg_vote`](#-indexing_node_reg_vote)

Indexing nodes vote for the registration of a new indexing node

Note: a newly created indexing node needs 7 days to be voted by other active indexing nodes

```shell
Usage:
  stchaincli tx register indexing_node_reg_vote [flags]

Flags:
  -a, --account-number uint                The account number of the signing account (offline mode only)
  -b, --broadcast-mode string              Transaction broadcasting mode (sync|async|block) (default "sync")
      --candidate-network-address string    (default "The network address of the candidate PP node")
      --candidate-owner-address string      (default "The owner address of the candidate PP node")
      --dry-run                            ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                        Fees to pay along with transaction; eg: 10uatom
      --from string                        Name or address of private key with which to sign
      --gas string                         gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float               adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string                  Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                      Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                               help for indexing_node_reg_vote
      --indent                             Add indent to JSON response
      --keyring-backend string             Select keyring's backend (os|file|test) (default "os")
      --ledger                             Use a connected Ledger device
      --memo string                        Memo to send along with transaction
      --node string                        <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --opinion                            Opinion of the vote for the registration of Indexing node.
  -s, --sequence uint                      The sequence number of the signing account (offline mode only)
      --trust-node                         Trust connected full node (don't verify proofs for responses) (default true)
      --voter-network-address string        (default "The address of the PP node that made the vote.")
  -y, --yes                                Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34 --trust-node
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Here, we add up one more indexing node voting

```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user
0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 374807
{"chain_id":"test-chain","account_number":"0","sequence":"3","fee":{"amount":[],"gas":"374807"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: CEA81289CA8D4CE88CF902F6A6F0256436A03598E7FDD2EC9919F5B3DC0D218C
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check if the new indexing node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "59",
    "result": [
        {
            "network_id": "sds://newIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 0,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-newIndexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T12:59:17.716682594Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`update-indexing-node`](#-update-indexing-node)

Update indexing node info

```shell
Usage:
  stchaincli tx register update-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
gas estimate: 361570
{"chain_id":"test-chain","account_number":"0","sequence":"4","fee":{"amount":[],"gas":"361570"},"msgs":[{"type":"register/MsgUpdateIndexingNode","value":{"network_id":"sds://updatedIndexingNode1","description":{"moniker":"sds://indexingNode2","identity":"","website":"","security_contact":"","details":""},"network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ../stchaincli query tx 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83 --trust-node
height: 386
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_indexing_node"},{"key":"module","value":"register"}]},{"type":"update_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_indexing_node
    - key: module
      value: register
  - type: update_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 361570
gasused: 360288
tx:
  msg:
  - network_id: sds://updatedIndexingNode1
    description:
      moniker: sds://indexingNode2
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 361570
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      OtQSVTPs40pf5IfnY0KTmok73fkJywj9HUFM+Tb8mnINoWnmnk3K4+SNuniIZKptnf8+kZ
      j+Q/wGzp+ZoA1nGA==
  memo: ""
timestamp: "2021-09-22T13:48:29Z"

```

Check if the new indexing node info has been modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "387",
    "result": [
        {
            "network_id": "sds://updatedIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode2",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T13:16:47.931105673Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`remove-indexing-node`](#-remove-indexing-node)

Remove an indexing node

```shell
Usage:
  stchaincli tx register remove-indexing-node <indexing_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-indexing-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 339643
{"chain_id":"test-chain","account_number":"0","sequence":"5","fee":{"amount":[],"gas":"339643"},"msgs":[{"type":"register/MsgRemoveIndexingNode","value":{"indexing_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44 --trust-node
height: 434
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: 0C08B0EAAC8A0610C6FACE9C03
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_indexing_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-1002777777"},{"key":"unbonding_mature_time","value":"2021-09-22T09:52:48-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_indexing_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-1002777777"
    - key: unbonding_mature_time
      value: "2021-09-22T09:52:48-04:00"
info: ""
gaswanted: 339643
gasused: 338361
tx:
  msg:
  - indexing_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 339643
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      BKyLQlxYbntV2r0bVUzsb7LTMER62NNuJO5dtZLUYIFAbXzs6vUrYf0wZtIwbnsTw89saz
      ian5XAjsx/9fLe2g==
  memo: ""
timestamp: "2021-09-22T13:52:29Z"

```

Check if the indexing node has been removed from the indexing-node list using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "451",
    "result": [
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>

### Query Command:

#### [`get-resource-nodes`](#get-resource-nodes)

Query all resource nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-resource-nodes [flags]

Flags:
      --details string            The node's (optional) details
      --height int                Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                      help for get-resource-nodes
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
      --trust-node                Trust connected full node (don't verify proofs for responses)
      --website string            The node's (optional) website
```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'
```

Query by moniker:

```shell
stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

#### [`get-indexing-nodes`](#get-indexing-nodes)

Query all indexing nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-indexing-nodes [flags]

Flags:
      --height int          Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                help for get-indexing-nodes
      --indent              Add indent to JSON response
      --ledger              Use a connected Ledger device
      --moniker string      (optional) The name of the node
      --network-id string   (optional) The network id of the node
      --node string         <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node          Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-indexing-nodes --network-id="sds://indexingNode1;sds://indexingNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --network-id="sds://indexingNode0;sds://indexingNode0" --trust-node
'[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

Query by moniker:

```shell
stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1;sds://indexingeNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1" --trust-node
'[{"network_id":"sds://indexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"},"suspend":false,"status":2,"tokens":"20000000000","owner_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","description":{"moniker":"sds://indexingNode1","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

***

## `Sds` Module

### Transactions

#### -[`upload`](#-upload)

Create and sign a file upload tx

```shell
Usage:
  stchaincli tx sds upload [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --file-hash string         Hash of uploaded file
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for upload
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
      --uploader string          Uploader of file
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
./stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
{"chain_id":"test-chain","account_number":"1","sequence":"0","fee":{"amount":[],"gas":"346363"},"msgs":[{"type":"sds/MsgFileUpload","value":{"file_hash":"AQofwLgt07A1O1npA4juorc97sqHKVW0FOvJns0+PB8=","reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","uploader":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
./stchaincli query tx 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF --trust-node
height: 2250
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"FileUpload","attributes":[{"key":"reporter","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"uploader","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"file_hash","value":"010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f"}]},{"type":"message","attributes":[{"key":"action","value":"FileUploadTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: FileUpload
    attributes:
    - key: reporter
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: uploader
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: file_hash
      value: 010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f
  - type: message
    attributes:
    - key: action
      value: FileUploadTx
    - key: module
      value: sds
info: ""
gaswanted: 346363
gasused: 345204
tx:
  msg:
  - file_hash:
    - 1
    - 10
    - 31
    - 192
    - 184
    - 45
    - 211
    - 176
    - 53
    - 59
    - 89
    - 233
    - 3
    - 136
    - 238
    - 162
    - 183
    - 61
    - 238
    - 202
    - 135
    - 41
    - 85
    - 180
    - 20
    - 235
    - 201
    - 158
    - 205
    - 62
    - 60
    - 31
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    uploader: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 346363
  signatures:
  - |
    pubkey: stpub1addwnpepqw8sjp3pf30c2vefcrf9ccckhkrhyttrnzqfss7put0hjqn239v56mfh4x4
    signature: !!binary |
      jqRzHFN1tpxYFq+WQ+C+6JPAit+PLC1Lo80LUPS5kl4o4V6s7VLALtjgVlP3WWnxXd3vwL
      dI8am241lM3cO0GQ==
  memo: ""
timestamp: "2021-09-22T17:38:42Z"
```

</details>

<br>

#### -[`prepay`](#-prepay)

Create and sign a prepay tx

```shell
Usage:
  stchaincli tx sds prepay <from_address> <coins> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for prepay
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
```shell
root@b6bddd9cd818:/stchaind#  ./stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 325912
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"325912"},"msgs":[{"type":"sds/MsgPrepay","value":{"sender":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","coins":[{"denom":"ustos","amount":"9000000000000"}]}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02 --trust-node
height: 1629
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"Prepay","attributes":[{"key":"reporter","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"coins","value":"9000000000000ustos"},{"key":"purchased","value":"346151175213"}]},{"type":"message","attributes":[{"key":"action","value":"SdsPrepayTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: Prepay
    attributes:
    - key: reporter
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: coins
      value: 9000000000000ustos
    - key: purchased
      value: "346151175213"
  - type: message
    attributes:
    - key: action
      value: SdsPrepayTx
    - key: module
      value: sds
info: ""
gaswanted: 325912
gasused: 324630
tx:
  msg:
  - sender: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    coins:
    - denom: ustos
      amount: "9000000000000"
  fee:
    amount: []
    gas: 325912
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      Kqa1HFhkl6xcLjt/Seqq0Ue3vD7dw6DrS//W8OyoKw4u1DnPs0m3QIpYqDtiw8ZxnvkwTr
      tv7qkOQWL5sdANmg==
  memo: ""
timestamp: "2021-09-22T16:07:48Z"

```

</details>

<br>

### Query Command:

#### [`upload`](#upload)

Query uploaded file info by hash

```shell
Usage:
  stchaincli query sds upload <file_hash> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for upload
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
"FileInfo:{\n\t\tHeight:\t\t\t\t2250\n  \t\tReporter:\t\t\tst1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya\n  \t\tUploader:\t\t\tst1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml\n\t}"
```

</details>

<br>


#### [`prepay`](#prepay)

Query balance of prepayment in volume Pool

```shell
Usage:
  stchaincli query sds prepay <acct_addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for prepay
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
"9000000000000"

```

</details>

<br>

***

## `Pot` Module

### Transactions

#### -[`report`](#-report)

Create and sign a file pot volume report tx

```shell
Usage:
  stchaincli tx pot report [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --epoch string             the epoch when this PoT message reported.
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for report
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --nodes-volume string      a string of KEY-VALUE pairs. The KEY is 'node_address' and the VALUE is the proof of traffic of this node
      --reference string          the hash used as a reference to this PoT report
      --reporter-addr string     the node address of reporter
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
gas estimate: 596984
{"chain_id":"test-chain","account_number":"0","sequence":"7","fee":{"amount":[],"gas":"596984"},"msgs":[{"type":"pot/MsgVolumeReport","value":{"nodes_volume":[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}],"reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","report_epoch":"1","report_reference":"100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F","reporter_owner":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB --trust-node
height: 1786
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"volume_report"},{"key":"module","value":"pot"},{"key":"sender","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"}]},{"type":"volume_report","attributes":[{"key":"total_consumed_ozone","value":"500000000.000000000000000000"},{"key":"report_reference","value":"31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"},{"key":"report_epoch","value":"1"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: volume_report
    - key: module
      value: pot
    - key: sender
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
  - type: volume_report
    attributes:
    - key: total_consumed_ozone
      value: "500000000.000000000000000000"
    - key: report_reference
      value: "31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"
    - key: report_epoch
      value: "1"
info: ""
gaswanted: 596984
gasused: 594702
tx:
  msg:
  - nodes_volume:
    - node_address: st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
      node_volume: "500000000"
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    report_epoch: "1"
    report_reference: 100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F
    reporter_owner: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 596984
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      WhACsa5AnAdTl6MKUZLt0FuVOvg0DKLk8s6MCRv6J6ggFm5QzbXIVijtPd15nhRsgKmtBi
      T4+GX+7XXfmWo4fA==
  memo: ""
timestamp: "2021-09-22T16:34:54Z"
```

check volume report using query command

```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

Also, we can get a concise response from REST API

```http request
http://127.0.0.1:1317/pot/report/epoch/1
```
Response:
```json
{
    "height": "1819",
    "result": {
        "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
        "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
    }
}
```

</details>

<br>

#### -[`withdraw`](#-withdraw)

withdraw Pot reward

```shell
Usage:
  stchaincli tx pot withdraw [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-address string      The address of the node to withdraw
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 331105
{"chain_id":"test-chain","account_number":"0","sequence":"10","fee":{"amount":[],"gas":"331105"},"msgs":[{"type":"pot/MsgWithdraw","value":{"amount":{"denom":"ustos","amount":"100"},"node_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784 --trust-node
height: 1875
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw"},{"key":"module","value":"pot"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"withdraw","attributes":[{"key":"amount","value":"100ustos"},{"key":"node_address","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"owner_address","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: withdraw
    - key: module
      value: pot
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: withdraw
    attributes:
    - key: amount
      value: 100ustos
    - key: node_address
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: owner_address
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
info: ""
gaswanted: 331105
gasused: 329823
tx:
  msg:
  - amount:
      denom: ustos
      amount: "100"
    node_address: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 331105
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      t0S0KQ+VPoq1ZqNfUvOB46i30xjJ/yKSmoBlQ58BrA4a+b3IDEZiQDvkv7D2rhKse8JjwR
      QOtYdPL113+vXV+A==
  memo: ""
timestamp: "2021-09-22T16:55:23Z"

```

</details>

<br>

### Query Command:

#### [`report`](#report)

Query volume report by epoch

```shell
Usage:
  stchaincli query pot report [flags]

Flags:
      --epoch string   the epoch when this PoT message reported.
      --height int     Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help           help for report
      --indent         Add indent to JSON response
      --ledger         Use a connected Ledger device
      --node string    <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node     Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

</details>

<br>

***
-->


## [`Others`](#others)

#### `config`
Create or query an application CLI configuration file.
```shell
Usage:
  stchaincli config <key> <value> [flags]

Flags:
      --get    print configuration value or its default if unset
  -h, --help   help for config
```

<details>
  <summary><b>Create Configuration Example</b></summary>

Tx command:
```shell
stchaincli config keyring-backend test --home=./build/node0/stchaincli
```
Output:
````shell
root@ff1a9ea8795a:/stchaind# ./stchaincli config keyring-backend local-test --home=./node0/stchaincli
  configuration saved to node0/stchaincli/config/config.toml
````

</details>

<br>

<details>
  <summary><b>Query Configuration Example</b></summary>

Query command:
```shell
stchaincli config --get=keyring-backend --home=./node0/stchaincli
```
Output:
````shell
root@ff1a9ea8795a:/stchaind# ./stchaincli config --get keyring-backend --home=./node0/stchaincli
  local-test
````

</details>

<br>

***

#### `keys`
Keys allows you to manage your local keystore for tendermint.

```shell
Usage:
  stchaincli keys [command]

Available Commands:
  mnemonic    Compute the bip39 mnemonic for some input entropy
  add         Add an encrypted private key (either newly generated or recovered), encrypt it, and save to disk
  export      Export private keys
  import      Import private keys into the local keybase
  list        List all keys
  show        Show key info for the given name
              
  delete      Delete the given keys
  parse       Parse address from hex to bech32 and vice versa
  migrate     Migrate keys from the legacy (db-based) Keybase

Flags:
  -h, --help                     help for keys
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli keys list --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```
Output:
````shell
root@4bed4f6fb8f9:/stchaind# ./stchaincli keys list --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
    - name: user0
      type: local
      address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
      mnemonic: ""
      threshold: 0
      pubkeys: []
````

</details>

<br>

***

#### `rest-server`
Start LCD (light-client daemon), a local REST server.

```shell
Usage:
  stchaincli rest-server [flags]

Flags:
      --height int           Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                 help for rest-server
      --indent               Add indent to JSON response
      --laddr string         The address for the server to listen on (default "tcp://localhost:1317")
      --ledger               Use a connected Ledger device
      --max-open uint        The number of maximum open connections (default 1000)
      --node string          <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --read-timeout uint    The RPC read timeout (in seconds) (default 10)
      --trust-node           Trust connected full node (don't verify proofs for responses)
      --unsafe-cors          Allows CORS requests from all domains. For development purposes only, use it at your own risk.
      --write-timeout uint   The RPC write timeout (in seconds) (default 10)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli rest-server --unsafe-cors --laddr tcp://localhost:1317 --node=tcp://localhost:26657 --home=./node0/stchaincli --chain-id=test-chain-localnet
```
Output:
````shell
root@261a0858ecae:/stchaind# ./stchaincli rest-server --unsafe-cors --laddr tcp://localhost:1317 --node=tcp://localhost:26657 --home=./node0/stchaincli --chain-id=test-chain-localnet
    I[2021-07-24|16:55:58.587] Starting application REST service (chain-id: "test-chain-localnet")... module=rest-server 
    I[2021-07-24|16:55:58.587] Starting RPC HTTP server on 127.0.0.1:1317   module=rest-server 
````

</details>

<br>


***

#### `status`
Query remote node for status.
```shell
Usage:
  stchaincli status [flags]

Flags:
  -h, --help          help for status
      --indent        Add indent to JSON response
  -n, --node string   Node to connect to (default "tcp://localhost:26657")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli status --chain-id=test-chain-localnet
```
Output:


```json
root@4bed4f6fb8f9:/stchaind# ./stchaincli status --chain-id=test-chain-localnet
    {
      "node_info": {
        "protocol_version": {
          "p2p": "7",
          "block": "10",
          "app": "0"
        },
        "id": "e196bf5b3e3d583b48e214cf683b7763686187c8",
        "listen_addr": "tcp://0.0.0.0:26656",
        "network": "test-chain-localnet",
        "version": "0.33.9",
        "channels": "4020212223303800",
        "moniker": "node0",
        "other": {
          "tx_index": "on",
          "rpc_address": "tcp://127.0.0.1:26657"
        }
      },
      "sync_info": {
        "latest_block_hash": "8CA3467E3BF22E17A1649BBA30AC27BC133F7C4E5E085FDEEAAA06D91F2C8A64",
        "latest_app_hash": "7554B2BF2D51F090109EA1DAB447E44EB43984CC2AE1E7A949A00363BDF148C7",
        "latest_block_height": "3898",
        "latest_block_time": "2021-07-24T04:08:54.426398218Z",
        "earliest_block_hash": "8B0BB90BAFA8FC9478782C4CFB71E4A7064E1ACF0AA01D5454716BCC41774761",
        "earliest_app_hash": "",
        "earliest_block_height": "1",
        "earliest_block_time": "2021-06-30T15:20:12.852765697Z",
        "catching_up": false
      },
      "validator_info": {
        "address": "8768780A615692B07081314B502B3C18340244EB",
        "pub_key": {
          "type": "tendermint/PubKeyEd25519",
          "value": "hN3zeGx6LkZcq9lKL+YlakpZLPfGHLPJo2SgrQgDFcs="
        },
        "voting_power": "100"
      }
    }
```

</details>

<br>


***

#### `version`
Print the app version.

```shell
Usage:
  stchaincli status [flags]

Flags:
  -h, --help          help for status
      --indent        Add indent to JSON response
  -n, --node string   Node to connect to (default "tcp://localhost:26657")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli version --chain-id=test-chain-localnet
```
Output:
````shell
root@4bed4f6fb8f9:/stchaind# ./stchaincli version --chain-id=test-chain-localnet
  v0.3.0
````

</details>

<br>

***


#### [`account`](#account)

Query account balance.

```shell
Usage:
  stchaincli query account <address> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for account
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
 ./stchaincli query account st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
```
Output:
```shell
root@d209e2a7d6a3:/stchaind# ./stchaincli query account st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain-localnet
|
  address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
  coins:
  - denom: ustos
    amount: "49999043185135473"
  public_key: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
  account_number: 0
  sequence: 52
```

</details>

<br>

#### [`tendermint-validator-set`](#tendermint-validator-set)
Get the full tendermint validator set at given height

```shell
Usage:
  stchaincli query tendermint-validator-set <height> [flags]

Flags:
  -h, --help          help for tendermint-validator-set
      --indent        indent JSON response
      --limit int     Query number of results returned per page (default 100)
  -n, --node string   Node to connect to (default "tcp://localhost:26657")
      --page int      Query a specific page of paginated results
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
./stchaincli query tendermint-validator-set 1 --trust-node
```
Output:
```shell
root@af05e6bced84:/stchaind# ./stchaincli query tendermint-validator-set 1 --trust-node
    blockheight: 1
    validators:
    - address: stvalcons1yw0f3vwqh9mfrxzptcslujj5tgsxmgqfyj5crp
      pubkey: stvalconspub1zcjduepq00dtcmtnxjmqugvlzmyc8ddrwu2mqskd077y5wkxqgfyk365xzlsm9vete
      proposerpriority: -300
      votingpower: 100
    - address: stvalcons1s9lxr438tafq5a88jcwfrkj0nkh0w7hzl233qx
      pubkey: stvalconspub1zcjduepqy4rzfu0jmefeh5cfmrjrfs57h2yleruhp3vkmsxa2qu4ux65xz4s3j6me8
      proposerpriority: 100
      votingpower: 100
    - address: stvalcons1sa58sznp26ftquypx994q2eurq6qy38tfm3rn3
      pubkey: stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc
      proposerpriority: 100
      votingpower: 100
    - address: stvalcons1hqxc7552yvxxjcj2s57e8ytekjnk3mnlpy60na
      pubkey: stvalconspub1zcjduepq7f8w4wt0vm7vr9xz6k8w5kraqqhrd3q9hp8vq8l0cgr5hw0tdnaqk4khxz
      proposerpriority: 100
      votingpower: 100
```

</details>

<br>

#### [`block`](#block)

Get verified data for a block at given height.

```shell
Usage:
  stchaincli query block <height> [flags]

Flags:
  -h, --help          help for block
  -n, --node string   Node to connect to (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query block  4560 --chain-id=test-chain-localnet
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query block  4560 --chain-id=test-chain-localnet
  {
    "block_id": {
        "hash": "39261B71FE0AB73FA55E47FD3272CF4915347BE150B9F144E657F26E178B9F0B",
        "parts": {
            "total": "1",
            "hash": "C8158F0485487CD36EA63FFA522222095A1DCBAA660A882550519576A4B6AA72"
        }
    },
    "block": {
        "header": {
            "version": {
                "block": "10",
                "app": "0"
            },
            "chain_id": "test-chain-localnet",
            "height": "4560",
            "time": "2021-07-25T17:58:08.769071908Z",
            "last_block_id": {
                "hash": "44B6E8AB1F94D3FAFF5AA9C26187E0323119ECC38173F98CDEA92477CAA91E46",
                "parts": {
                    "total": "1",
                    "hash": "6431AF94E384CE5800F5653436F3C3B73F70BFC8CC0FFCFF9E5AE03EA0258E09"
                }
            },
            "last_commit_hash": "3AE7BBD8E2856B2AE8B26EF089B66BF4A877EE5C68238278F433C1FB6018F570",
            "data_hash": "",
            "validators_hash": "49E7F0C8F257AFB75071CD3D9167A5B4536388A385EE9A5F5C437493B1378742",
            "next_validators_hash": "49E7F0C8F257AFB75071CD3D9167A5B4536388A385EE9A5F5C437493B1378742",
            "consensus_hash": "048091BC7DDC283F77BFBF91D73C44DA58C3DF8A9CBC867405D8B7F3DAADA22F",
            "app_hash": "6570781E66062F1FC021059E0EDF258F14096F7B090A7E2B0882E218024DAC41",
            "last_results_hash": "",
            "evidence_hash": "",
            "proposer_address": "8768780A615692B07081314B502B3C18340244EB"
        },
        "data": {
            "txs": null
        },
        "evidence": {
            "evidence": null
        },
        "last_commit": {
            "height": "4559",
            "round": "0",
            "block_id": {
                "hash": "44B6E8AB1F94D3FAFF5AA9C26187E0323119ECC38173F98CDEA92477CAA91E46",
                "parts": {
                    "total": "1",
                    "hash": "6431AF94E384CE5800F5653436F3C3B73F70BFC8CC0FFCFF9E5AE03EA0258E09"
                }
            },
            "signatures": [
                {
                    "block_id_flag": 2,
                    "validator_address": "239E98B1C0B9769198415E21FE4A545A206DA009",
                    "timestamp": "2021-07-25T17:58:08.783458494Z",
                    "signature": "wAsxcMdzLk/iehYdk3DTT4f2zWO1BNfslgDLbxnRf2haUcdPTflJlUrN99xjRRQDuTy7rcUPy/lf9FfcEpAhAg=="
                },
                {
                    "block_id_flag": 2,
                    "validator_address": "817E61D6275F520A74E7961C91DA4F9DAEF77AE2",
                    "timestamp": "2021-07-25T17:58:08.780207236Z",
                    "signature": "USakFV2Zjzvz21JnxkEYMa+04qB5zvt344x9Zv4Fv9IJ7uAHAIK2vcq5ZYKEdXw26EC9Wa6jHmG4SpVQAIrnDQ=="
                },
                {
                    "block_id_flag": 2,
                    "validator_address": "8768780A615692B07081314B502B3C18340244EB",
                    "timestamp": "2021-07-25T17:58:08.769071908Z",
                    "signature": "RXMxe7/B+1bqEymo9xlie1KJ5/H4oWVeoEjg0DG7i57x6kVR7sdkkdLlDPpGqyeZRQ6wyyYNxb9PdrCmWsfpCQ=="
                },
                {
                    "block_id_flag": 2,
                    "validator_address": "B80D8F528A230C69624A853D939179B4A768EE7F",
                    "timestamp": "2021-07-25T17:58:08.75173712Z",
                    "signature": "YE6chplIrNrhcxgIWeoB4ho2dYxZkmmxOLxnjntzP/fhGQZpRZ2TIs0QQ8nK882f6607YnPl3s2HK5QvDcRkBw=="
                }
            ]
        }
    }
}
```
</details>

<br>

#### [`txs`](#txs)

Search for transactions that match the exact given events where results are paginated.
Each event takes the form of '{eventType}.{eventAttribute}={value}'. Please refer
to each module's documentation for the full set of events to query for.

```shell
Usage:
  stchaincli query txs [flags]

Flags:
      --events string   list of transaction events in the form of {eventType}.{eventAttribute}={value}
  -h, --help            help for txs
      --limit uint32    Query number of transactions results per page returned (default 30)
  -n, --node string     Node to connect to (default "tcp://localhost:26657")
      --page uint32     Query a specific page of paginated results (default 1)
      --trust-node      Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
./stchaincli query txs --events 'message.sender=st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k' --home=./node0/stchaincli --chain-id=test-chain-localnet --limit=20
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query txs --events 'message.sender=st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k' --home=./node0/stchaincli --chain-id=test-chain-localnet --limit=20
  {
    "total_count": "2",
    "count": "2",
    "page_number": "1",
    "page_total": "1",
    "limit": "20",
    "txs": [
        {
            "height": "3681",
            "txhash": "EA0AB730219917533E73B1509EC38AE26614B2A8C4C4EA4E90026262127E8672",
            "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"vote\"},{\"key\":\"module\",\"value\":\"governance\"},{\"key\":\"sender\",\"value\":\"st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k\"}]},{\"type\":\"proposal_vote\",\"attributes\":[{\"key\":\"option\",\"value\":\"Yes\"},{\"key\":\"proposal_id\",\"value\":\"7\"}]}]}]",
            "logs": [
                {
                    "msg_index": 0,
                    "log": "",
                    "events": [
                        {
                            "type": "message",
                            "attributes": [
                                {
                                    "key": "action",
                                    "value": "vote"
                                },
                                {
                                    "key": "module",
                                    "value": "governance"
                                },
                                {
                                    "key": "sender",
                                    "value": "st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k"
                                }
                            ]
                        },
                        {
                            "type": "proposal_vote",
                            "attributes": [
                                {
                                    "key": "option",
                                    "value": "Yes"
                                },
                                {
                                    "key": "proposal_id",
                                    "value": "7"
                                }
                            ]
                        }
                    ]
                }
            ],
            "gas_wanted": "200000",
            "gas_used": "38472",
            "tx": {
                "type": "cosmos-sdk/StdTx",
                "value": {
                    "msg": [
                        {
                            "type": "cosmos-sdk/MsgVote",
                            "value": {
                                "proposal_id": "7",
                                "voter": "st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k",
                                "option": "Yes"
                            }
                        }
                    ],
                    "fee": {
                        "amount": [],
                        "gas": "200000"
                    },
                    "signatures": [
                        {
                            "pub_key": {
                                "type": "tendermint/PubKeySecp256k1",
                                "value": "A8h5ZfH926q3EMdHeOdT2Z5W1KDjOc3LT33quKK8uCdZ"
                            },
                            "signature": "yE56xpZ4OI3+HxQr5bklYHuAOspKlwVC7hiSKnja63khIlU+TTnEhgoRvNgYub58HVbOBtslHU7QncNKSWEEbg=="
                        }
                    ],
                    "memo": ""
                }
            },
            "timestamp": "2021-07-23T14:41:18Z"
        },
        {
            "height": "4400",
            "txhash": "D21722FE6C3DE53268EEAF1A9C433DACF635B2715F6B5DCFBD5EED7B28705BE8",
            "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"vote\"},{\"key\":\"module\",\"value\":\"governance\"},{\"key\":\"sender\",\"value\":\"st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k\"}]},{\"type\":\"proposal_vote\",\"attributes\":[{\"key\":\"option\",\"value\":\"Yes\"},{\"key\":\"proposal_id\",\"value\":\"9\"}]}]}]",
            "logs": [
                {
                    "msg_index": 0,
                    "log": "",
                    "events": [
                        {
                            "type": "message",
                            "attributes": [
                                {
                                    "key": "action",
                                    "value": "vote"
                                },
                                {
                                    "key": "module",
                                    "value": "governance"
                                },
                                {
                                    "key": "sender",
                                    "value": "st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k"
                                }
                            ]
                        },
                        {
                            "type": "proposal_vote",
                            "attributes": [
                                {
                                    "key": "option",
                                    "value": "Yes"
                                },
                                {
                                    "key": "proposal_id",
                                    "value": "9"
                                }
                            ]
                        }
                    ]
                }
            ],
            "gas_wanted": "200000",
            "gas_used": "38508",
            "tx": {
                "type": "cosmos-sdk/StdTx",
                "value": {
                    "msg": [
                        {
                            "type": "cosmos-sdk/MsgVote",
                            "value": {
                                "proposal_id": "9",
                                "voter": "st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k",
                                "option": "Yes"
                            }
                        }
                    ],
                    "fee": {
                        "amount": [],
                        "gas": "200000"
                    },
                    "signatures": [
                        {
                            "pub_key": {
                                "type": "tendermint/PubKeySecp256k1",
                                "value": "A8h5ZfH926q3EMdHeOdT2Z5W1KDjOc3LT33quKK8uCdZ"
                            },
                            "signature": "+w/Qhm6JdyQLXsquiKe0WCqCNjqois2Zhc76h0AphDhQZTKlpD9qlVuA/BX7gmVrmiUdqG/G4YExu8XkQSvnSg=="
                        }
                    ],
                    "memo": ""
                }
            },
            "timestamp": "2021-07-25T00:36:47Z"
        }
    ]
}
```
</details>

<br>

#### [`tx`](#tx)

Query for a transaction by hash in a committed block.

```shell
Usage:
  stchaincli query tx <hash> [flags]

Flags:
  -h, --help          help for tx
  -n, --node string   Node to connect to (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
./stchaincli query tx 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08 --chain-id=test-chain-localnet
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query tx 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08 --chain-id=test-chain-localnet
    height: 657
    txhash: 294F64594EA4B6D608AE3E1C080E3C5363C1A2CA2FB0AD171517E8A0F0D7CD08
    codespace: ""
    code: 0
    data: ""
    rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw_delegator_reward"},{"key":"module","value":"distribution"},{"key":"sender","value":"st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda"}]},{"type":"withdraw_rewards","attributes":[{"key":"amount"},{"key":"validator","value":"stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k"}]}]}]'
    logs:
    - msgindex: 0
      log: ""
      events:
      - type: message
        attributes:
        - key: action
          value: withdraw_delegator_reward
        - key: module
          value: distribution
        - key: sender
          value: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
      - type: withdraw_rewards
        attributes:
        - key: amount
          value: ""
        - key: validator
          value: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
    info: ""
    gaswanted: 200000
    gasused: 76692
    tx:
      msg:
      - delegator_address: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
        validator_address: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
      fee:
        amount: []
        gas: 200000
      signatures:
      - |
        pubkey: stpub1addwnpepqtve9pagyps72e0j253cr64ca9edufa2qtg6qep38vhnhaz0z04kvmv3x60
        signature: !!binary |
          G3TKyP6/AUgIrmdqWCcBFFB9KK/+5bFwZ/VoLVMUGrMnamLFEOFIEoRhwsRSja3Wr4NgvS
          bX1y72qWdgDGraAQ==
      memo: ""
    timestamp: "2021-07-22T19:56:53Z"
```

</details>

<br>

***

### `register` Module

### Transactions


#### -[`create-resource-node`](#-create-resource-node)

Create a new resource node

```shell
Usage:
  stchaincli tx register create-resource-node [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for delegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"440467"},"msgs":[{"type":"register/MsgCreateResourceNode","value":{"network_id":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-resource4","identity":"","website":"","security_contact":"","details":""},"node_type":"1: computation"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3 --trust-node
height: 6
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"pub_key","value":"eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_resource_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: pub_key
      value: eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_resource_node
    - key: module
      value: register
info: ""
gaswanted: 440467
gasused: 438155
tx:
  msg:
  - network_id: sds://resourcenode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-resource4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: '1: computation'
  fee:
    amount: []
    gas: 440467
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      T1QrJ9VfhDjud3tu8Ql4ge/6CdOJAY2s4LpVoUVo5E5reNaEGBCwsBbKXH1qvKnAXV6mVl
      yAXKQ5BqT7DCEqxQ==
  memo: ""
timestamp: "2021-09-21T18:04:31Z"
```

Check if the new resource node in the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "14",
    "result": [
        {
            "network_id": "sds://resourcenode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resource4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "1: computation",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
    ...
      ]
}
```

</details>

<br>

#### -[`update-resource-node`](#-update-resource-node)

Update a resource node info

```shell
Usage:
  stchaincli tx register update-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-resource-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-type int             The value of node_type is determined by the three node types('storage', 'database'', and 'computation') and their arbitrary combinations.
                                  Suppose, we define:
                                        computation     = 1,
                                        database        = 2,
                                        storage         = 4,
                                  Then, their combinations:
                                        computation && database                         = 1 + 2 = 3,
                                        computation && storage                          = 1 + 4 = 5,
                                        database && storage                             = 2 + 4 = 6,
                                        computation && database && storage              = 1 + 2 + 4 = 7,
                                  As a result, the value of node_type should be one of the following digits:
                                        1:  "computation",
                                        2:  "database",
                                        3:  "computation/database",
                                        4:  "storage",
                                        5:  "computation/storage",
                                        6:  "database/storage",
                                        7:  "computation/database/storage"
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=7 --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"355375"},"msgs":[{"type":"register/MsgUpdateResourceNode","value":{"network_id":"sds://resourceNode1","description":{"moniker":"sds-resourceNode4","identity":"","website":"","security_contact":"","details":""},"node_type":"7","network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: "" 
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7 --trust-node
height: 338
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_resource_node"},{"key":"module","value":"register"}]},{"type":"update_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_resource_node
    - key: module
      value: register
  - type: update_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 355375
gasused: 354093
tx:
  msg:
  - network_id: sds://resourceNode1
    description:
      moniker: sds-resourceNode4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: "7"
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 355375
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      0WxDQ9a1CowrgSwjUHw9aVLResnfAyJ2Rn7f/VbeLXQjgaOh5qwuMkiYvHHtlljwdcrJj3
      R0zeOKoxNRVbOrLw==
  memo: ""
timestamp: "2021-09-21T19:47:44Z"
```

Check if the new resource node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "363",
    "result": [
        {
            "network_id": "sds://resourceNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resourceNode4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "7",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
        ...
      ]
}
```

</details>

<br>


#### -[`remove-resource-node`](#-remove-resource-node)

remove a resource node

```shell
Usage:
  stchaincli tx register remove-resource-node <resource_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-resource-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"345418"},"msgs":[{"type":"register/MsgRemoveResourceNode","value":{"resource_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1 --trust-node
height: 801
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: 0C08B8ABAA8A061094A9A7EE01
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_resource_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-38568376"},{"key":"unbonding_mature_time","value":"2021-09-21T22:32:24-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_resource_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-38568376"
    - key: unbonding_mature_time
      value: "2021-09-21T22:32:24-04:00"
info: ""
gaswanted: 345418
gasused: 344226
tx:
  msg:
  - resource_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 345418
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZKyB9BFHP+6eyOmZ5rKOwvEd/+zpDnlH80iQfp4SPhBdgUcJnjf3KIYfGjKQL/taylCTcF
      I54k9yuZy4j1s+bQ==
  memo: ""
timestamp: "2021-09-22T02:32:05Z"

```

Check if the resource node has benn removed from the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
  "height": "832",
  "result": [
    {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode2",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
      },
      "suspend": false,
      "status": 2,
      "tokens": "200000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode2",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode3",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Agogj/9LY3N9ZGRg+rkjMQgTRaJ6u7apKePI6TCX8NUY"
      },
      "suspend": false,
      "status": 2,
      "tokens": "30000000000",
      "owner_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "description": {
        "moniker": "sds://resourceNode3",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "4",
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```

</details>

<br>


#### -[`create-indexing-node`](#-create-indexing-node)

Create a new indexing node

```shell
Usage:
  stchaincli tx register create-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for create-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --pubkey string             The Bech32 encoded PubKey of the node
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"429140"},"msgs":[{"type":"register/MsgCreateIndexingNode","value":{"network_id":"sds://newIndexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-newIndexingNode1","identity":"","website":"","security_contact":"","details":""}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D --trust-node
height: 6
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_indexing_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_indexing_node
    - key: module
      value: register
info: ""
gaswanted: 429140
gasused: 426918
tx:
  msg:
  - network_id: sds://newIndexingNode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-newIndexingNode1
      identity: ""
      website: ""
      security_contact: ""
      details: ""
  fee:
    amount: []
    gas: 429140
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZPhZ0OOf8jr/8EwenTcRUO2S2h3D+EcBOpq5te/0cgF+xnA6snUYqqumubU/ycAqHzFUpN
      wM0lGrBlMZQaM+qQ==
  memo: ""
timestamp: "2021-09-22T13:16:42Z"
```

</details>
<br>

#### -[`indexing_node_reg_vote`](#-indexing_node_reg_vote)

Indexing nodes vote for the registration of a new indexing node

Note: a newly created indexing node needs 7 days to be voted by other active indexing nodes

```shell
Usage:
  stchaincli tx register indexing_node_reg_vote [flags]

Flags:
  -a, --account-number uint                The account number of the signing account (offline mode only)
  -b, --broadcast-mode string              Transaction broadcasting mode (sync|async|block) (default "sync")
      --candidate-network-address string    (default "The network address of the candidate PP node")
      --candidate-owner-address string      (default "The owner address of the candidate PP node")
      --dry-run                            ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                        Fees to pay along with transaction; eg: 10uatom
      --from string                        Name or address of private key with which to sign
      --gas string                         gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float               adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string                  Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                      Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                               help for indexing_node_reg_vote
      --indent                             Add indent to JSON response
      --keyring-backend string             Select keyring's backend (os|file|test) (default "os")
      --ledger                             Use a connected Ledger device
      --memo string                        Memo to send along with transaction
      --node string                        <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --opinion                            Opinion of the vote for the registration of Indexing node.
  -s, --sequence uint                      The sequence number of the signing account (offline mode only)
      --trust-node                         Trust connected full node (don't verify proofs for responses) (default true)
      --voter-network-address string        (default "The address of the PP node that made the vote.")
  -y, --yes                                Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34 --trust-node
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Here, we add up one more indexing node voting

```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user
0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 374807
{"chain_id":"test-chain","account_number":"0","sequence":"3","fee":{"amount":[],"gas":"374807"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: CEA81289CA8D4CE88CF902F6A6F0256436A03598E7FDD2EC9919F5B3DC0D218C
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check if the new indexing node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "59",
    "result": [
        {
            "network_id": "sds://newIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 0,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-newIndexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T12:59:17.716682594Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`update-indexing-node`](#-update-indexing-node)

Update indexing node info

```shell
Usage:
  stchaincli tx register update-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
gas estimate: 361570
{"chain_id":"test-chain","account_number":"0","sequence":"4","fee":{"amount":[],"gas":"361570"},"msgs":[{"type":"register/MsgUpdateIndexingNode","value":{"network_id":"sds://updatedIndexingNode1","description":{"moniker":"sds://indexingNode2","identity":"","website":"","security_contact":"","details":""},"network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ../stchaincli query tx 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83 --trust-node
height: 386
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_indexing_node"},{"key":"module","value":"register"}]},{"type":"update_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_indexing_node
    - key: module
      value: register
  - type: update_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 361570
gasused: 360288
tx:
  msg:
  - network_id: sds://updatedIndexingNode1
    description:
      moniker: sds://indexingNode2
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 361570
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      OtQSVTPs40pf5IfnY0KTmok73fkJywj9HUFM+Tb8mnINoWnmnk3K4+SNuniIZKptnf8+kZ
      j+Q/wGzp+ZoA1nGA==
  memo: ""
timestamp: "2021-09-22T13:48:29Z"

```

Check if the new indexing node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "387",
    "result": [
        {
            "network_id": "sds://updatedIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode2",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T13:16:47.931105673Z"
        },
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>


#### -[`remove-indexing-node`](#-remove-indexing-node)

Remove an indexing node

```shell
Usage:
  stchaincli tx register remove-indexing-node <indexing_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-indexing-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 339643
{"chain_id":"test-chain","account_number":"0","sequence":"5","fee":{"amount":[],"gas":"339643"},"msgs":[{"type":"register/MsgRemoveIndexingNode","value":{"indexing_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44 --trust-node
height: 434
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: 0C08B0EAAC8A0610C6FACE9C03
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_indexing_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-1002777777"},{"key":"unbonding_mature_time","value":"2021-09-22T09:52:48-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_indexing_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-1002777777"
    - key: unbonding_mature_time
      value: "2021-09-22T09:52:48-04:00"
info: ""
gaswanted: 339643
gasused: 338361
tx:
  msg:
  - indexing_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 339643
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      BKyLQlxYbntV2r0bVUzsb7LTMER62NNuJO5dtZLUYIFAbXzs6vUrYf0wZtIwbnsTw89saz
      ian5XAjsx/9fLe2g==
  memo: ""
timestamp: "2021-09-22T13:52:29Z"

```

Check if the indexing node has benn removed from the indexing-node list using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "451",
    "result": [
        {
            "network_id": "sds://indexingNode0",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
            },
            "suspend": false,
            "status": 2,
            "tokens": "100000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode0",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        },
        {
            "network_id": "sds://indexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
            },
            "suspend": false,
            "status": 2,
            "tokens": "20000000000",
            "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
            "description": {
                "moniker": "sds://indexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "0001-01-01T00:00:00Z"
        }
    ]
}
```

</details>

<br>

### Query Command:

#### [`get-resource-nodes`](#get-resource-nodes)

Query all resource nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-resource-nodes [flags]

Flags:
      --details string            The node's (optional) details
      --height int                Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                      help for get-resource-nodes
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
      --trust-node                Trust connected full node (don't verify proofs for responses)
      --website string            The node's (optional) website
```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'
```

Query by moniker:

```shell
stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

#### [`get-indexing-nodes`](#get-indexing-nodes)

Query all indexing nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-indexing-nodes [flags]

Flags:
      --height int          Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                help for get-indexing-nodes
      --indent              Add indent to JSON response
      --ledger              Use a connected Ledger device
      --moniker string      (optional) The name of the node
      --network-id string   (optional) The network id of the node
      --node string         <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node          Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-indexing-nodes --network-id="sds://indexingNode1;sds://indexingNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --network-id="sds://indexingNode0;sds://indexingNode0" --trust-node
'[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

Query by moniker:

```shell
stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1;sds://indexingeNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1" --trust-node
'[{"network_id":"sds://indexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"},"suspend":false,"status":2,"tokens":"20000000000","owner_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","description":{"moniker":"sds://indexingNode1","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

***

### `sds` Module

### Transactions

#### -[`upload`](#-upload)

Create and sign a file upload tx

```shell
Usage:
  stchaincli tx sds upload [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --file-hash string         Hash of uploaded file
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for upload
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
      --uploader string          Uploader of file
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
./stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
{"chain_id":"test-chain","account_number":"1","sequence":"0","fee":{"amount":[],"gas":"346363"},"msgs":[{"type":"sds/MsgFileUpload","value":{"file_hash":"AQofwLgt07A1O1npA4juorc97sqHKVW0FOvJns0+PB8=","reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","uploader":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
./stchaincli query tx 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF --trust-node
height: 2250
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"FileUpload","attributes":[{"key":"reporter","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"uploader","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"file_hash","value":"010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f"}]},{"type":"message","attributes":[{"key":"action","value":"FileUploadTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: FileUpload
    attributes:
    - key: reporter
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: uploader
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: file_hash
      value: 010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f
  - type: message
    attributes:
    - key: action
      value: FileUploadTx
    - key: module
      value: sds
info: ""
gaswanted: 346363
gasused: 345204
tx:
  msg:
  - file_hash:
    - 1
    - 10
    - 31
    - 192
    - 184
    - 45
    - 211
    - 176
    - 53
    - 59
    - 89
    - 233
    - 3
    - 136
    - 238
    - 162
    - 183
    - 61
    - 238
    - 202
    - 135
    - 41
    - 85
    - 180
    - 20
    - 235
    - 201
    - 158
    - 205
    - 62
    - 60
    - 31
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    uploader: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 346363
  signatures:
  - |
    pubkey: stpub1addwnpepqw8sjp3pf30c2vefcrf9ccckhkrhyttrnzqfss7put0hjqn239v56mfh4x4
    signature: !!binary |
      jqRzHFN1tpxYFq+WQ+C+6JPAit+PLC1Lo80LUPS5kl4o4V6s7VLALtjgVlP3WWnxXd3vwL
      dI8am241lM3cO0GQ==
  memo: ""
timestamp: "2021-09-22T17:38:42Z"
```

</details>

<br>

#### -[`prepay`](#-prepay)

Create and sign a prepay tx

```shell
Usage:
  stchaincli tx sds prepay <from_address> <coins> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for prepay
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind#  ./stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 325912
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"325912"},"msgs":[{"type":"sds/MsgPrepay","value":{"sender":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","coins":[{"denom":"ustos","amount":"9000000000000"}]}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02 --trust-node
height: 1629
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"Prepay","attributes":[{"key":"reporter","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"coins","value":"9000000000000ustos"},{"key":"purchased","value":"346151175213"}]},{"type":"message","attributes":[{"key":"action","value":"SdsPrepayTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: Prepay
    attributes:
    - key: reporter
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: coins
      value: 9000000000000ustos
    - key: purchased
      value: "346151175213"
  - type: message
    attributes:
    - key: action
      value: SdsPrepayTx
    - key: module
      value: sds
info: ""
gaswanted: 325912
gasused: 324630
tx:
  msg:
  - sender: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    coins:
    - denom: ustos
      amount: "9000000000000"
  fee:
    amount: []
    gas: 325912
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      Kqa1HFhkl6xcLjt/Seqq0Ue3vD7dw6DrS//W8OyoKw4u1DnPs0m3QIpYqDtiw8ZxnvkwTr
      tv7qkOQWL5sdANmg==
  memo: ""
timestamp: "2021-09-22T16:07:48Z"

```

</details>

<br>

### Query Command:

#### [`upload`](#upload)

Query uploaded file info by hash

```shell
Usage:
  stchaincli query sds upload <file_hash> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for upload
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
"FileInfo:{\n\t\tHeight:\t\t\t\t2250\n  \t\tReporter:\t\t\tst1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya\n  \t\tUploader:\t\t\tst1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml\n\t}"
```

</details>

<br>


#### [`prepay`](#prepay)

Query balance of prepayment in volume Pool

```shell
Usage:
  stchaincli query sds prepay <acct_addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for prepay
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
"9000000000000"

```

</details>

<br>

***

### `pot` Module

### Transactions

#### -[`foundation-deposit`](#-foundation-deposit)
Deposit to foundation account


```shell
Usage:
  stchaincli tx pot foundation-deposit [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for foundation-deposit
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --gas=auto
```

Output:
```shell
root@f38e5afe8a41:/stchaind# ./stchaincli tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test --gas=auto
gas estimate: 323098
{"chain_id":"test-chain-localnet","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"323098"},"msgs":[{"type":"pot/MsgFoundationDeposit","value":{"amount":{"denom":"ustos","amount":"400000000000000"},"from":"st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@f38e5afe8a41:/stchaind# ./stchaincli q tx 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55 --trust-node
height: 30
txhash: 8702CB1C33F3A8459E2D8893F3274A1D95AF31C60B12DE359D0431BE6387DC55
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"foundation_deposit","attributes":[{"key":"amount","value":"400000000000000ustos"}]},{"type":"message","attributes":[{"key":"action","value":"foundation_deposit"},{"key":"module","value":"pot"},{"key":"sender","value":"st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: foundation_deposit
    attributes:
    - key: amount
      value: 400000000000000ustos
  - type: message
    attributes:
    - key: action
      value: foundation_deposit
    - key: module
      value: pot
    - key: sender
      value: st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x
info: ""
gaswanted: 323098
gasused: 321810
tx:
  msg:
  - amount:
      denom: ustos
      amount: "400000000000000"
    from: st13rzt6mzep4wh3tzzppk2uvtapw6pnmdcr8nr2x
  fee:
    amount: []
    gas: 323098
  signatures:
  - |
    pubkey: stpub1addwnpepq0zdev3ejdpxaz8gvwuhxdqa9ca72n4y0efefnwhkv0x2qp6jx6vv7npy4l
    signature: !!binary |
      Urj9WfI4EokrSyotvcVezUz0g9bCaAVK3h0IHvykWzYs8+e+ieZnQohXFAsEJYo8ygmSU9
      GxdFvMafBfscrI1g==
  memo: ""
timestamp: "2021-10-04T16:29:06Z"
```
</details>
<br>

#### -[`report`](#-report)

Create and sign a file pot volume report tx

```shell
Usage:
  stchaincli tx pot report [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --epoch string             the epoch when this PoT message reported.
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for report
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --nodes-volume string      a string of KEY-VALUE pairs. The KEY is 'node_address' and the VALUE is the proof of traffic of this node
      --reference string          the hash used as a reference to this PoT report
      --reporter-addr string     the node address of reporter
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
gas estimate: 596984
{"chain_id":"test-chain","account_number":"0","sequence":"7","fee":{"amount":[],"gas":"596984"},"msgs":[{"type":"pot/MsgVolumeReport","value":{"nodes_volume":[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}],"reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","report_epoch":"1","report_reference":"100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F","reporter_owner":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB --trust-node
height: 1786
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"volume_report"},{"key":"module","value":"pot"},{"key":"sender","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"}]},{"type":"volume_report","attributes":[{"key":"total_consumed_ozone","value":"500000000.000000000000000000"},{"key":"report_reference","value":"31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"},{"key":"report_epoch","value":"1"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: volume_report
    - key: module
      value: pot
    - key: sender
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
  - type: volume_report
    attributes:
    - key: total_consumed_ozone
      value: "500000000.000000000000000000"
    - key: report_reference
      value: "31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"
    - key: report_epoch
      value: "1"
info: ""
gaswanted: 596984
gasused: 594702
tx:
  msg:
  - nodes_volume:
    - node_address: st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
      node_volume: "500000000"
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    report_epoch: "1"
    report_reference: 100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F
    reporter_owner: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 596984
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      WhACsa5AnAdTl6MKUZLt0FuVOvg0DKLk8s6MCRv6J6ggFm5QzbXIVijtPd15nhRsgKmtBi
      T4+GX+7XXfmWo4fA==
  memo: ""
timestamp: "2021-09-22T16:34:54Z"
```

check volume report using query command

```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

Also, we can get a concise response from REST API

```http request
http://127.0.0.1:1317/pot/report/epoch/1
```
Response:
```json
{
    "height": "1819",
    "result": {
        "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
        "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
    }
}
```

</details>

<br>

#### -[`withdraw`](#-withdraw)

withdraw POT reward

```shell
Usage:
  stchaincli tx pot withdraw [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-address string      The address of the node to withdraw
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 331105
{"chain_id":"test-chain","account_number":"0","sequence":"10","fee":{"amount":[],"gas":"331105"},"msgs":[{"type":"pot/MsgWithdraw","value":{"amount":{"denom":"ustos","amount":"100"},"node_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784 --trust-node
height: 1875
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw"},{"key":"module","value":"pot"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"withdraw","attributes":[{"key":"amount","value":"100ustos"},{"key":"node_address","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"owner_address","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: withdraw
    - key: module
      value: pot
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: withdraw
    attributes:
    - key: amount
      value: 100ustos
    - key: node_address
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: owner_address
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
info: ""
gaswanted: 331105
gasused: 329823
tx:
  msg:
  - amount:
      denom: ustos
      amount: "100"
    node_address: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 331105
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      t0S0KQ+VPoq1ZqNfUvOB46i30xjJ/yKSmoBlQ58BrA4a+b3IDEZiQDvkv7D2rhKse8JjwR
      QOtYdPL113+vXV+A==
  memo: ""
timestamp: "2021-09-22T16:55:23Z"

```

</details>

<br>

### Query Command:

#### [`report`](#report)

Query volume report by epoch

```shell
Usage:
  stchaincli query pot report [flags]

Flags:
      --epoch string   the epoch when this PoT message reported.
      --height int     Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help           help for report
      --indent         Add indent to JSON response
      --ledger         Use a connected Ledger device
      --node string    <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node     Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

</details>

<br>

***





