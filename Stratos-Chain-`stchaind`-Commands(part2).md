## Register Module

### Transactions


#### -[`create-resource-node`](#-create-resource-node)
Create a new resource node
```shell
Usage:
  stchaind tx register create-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string        Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                      help for create-resource-node
      --identity string           The (optional) identity signature (ex. UPort or Keybase)
      --keyring-dir string        The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-address string    The address of the PP node
      --node-type uint32          The value of node_type is determined by the three node types (storage=4/database=2/computation=1) and their arbitrary combinations.
      --note string               Note to add a description to the transaction (previously --memo)
      --offline                   Offline mode (does not allow any online functionality
  -o, --output string             Output format (text|json) (default "json")
      --pubkey string             The resource node's Protobuf JSON encoded public key
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --sign-mode string          Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint       Set a block timeout height to prevent the tx from being committed past a certain height
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation


  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register create-resource-node --network-address=<network-address> --amount=<amount> --pubkey=<pubkey of resource node> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --moniker=<name of resource node> --node-type=<resource node type, int 1~7> --gas=auto
```
Example:
```shell
stchaind tx register create-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --amount=100000ustos --pubkey=stsdspub1zcjduepqmrsput8d8c4tqeztrwzjjntg0jdgvmuyd5pur2g0chpxv5cccdsq4drddm --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=testchain_1-1 --home=node/stchaind --keyring-backend=test --moniker=resource-node0 --node-type=1 --gas=auto
```

There are three ways to check if the new resource node in the resource-node list:
* Client Command
* REST API
* GRPC Command

Client Command

```http request
stchaind query register get-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
```

Response:
```shell
creation_time: "2022-06-15T14:27:21.985289548Z"
description:
  details: ""
  identity: ""
  moniker: resource-node0
  security_contact: ""
  website: ""
network_address: stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
node_type: 1
owner_address: st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw
pubkey:
  '@type': /cosmos.crypto.ed25519.PubKey
  key: 2OAeLO0+KrBkSxuFKU1ofJqGb4RtA8GpD8XCZlMYw2A=
status: BOND_STATUS_BONDED
suspend: true
tokens: "100000"

}
```

REST API
```http request
http://127.0.0.1:1317/register/staking/address/stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
```

Response:
```shell
{
    "height": "141",
    "result": {
        "network_address": "stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv",
        "pubkey": {
            "type": "tendermint/PubKeyEd25519",
            "value": "2OAeLO0+KrBkSxuFKU1ofJqGb4RtA8GpD8XCZlMYw2A="
        },
        "suspend": true,
        "status": 3,
        "tokens": "100000",
        "owner_address": "st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw",
        "description": {
            "moniker": "resource-node0",
            "identity": "",
            "website": "",
            "security_contact": "",
            "details": ""
        },
        "creation_time": "2022-06-15T14:27:21.985289548Z",
        "node_type": 1,
        "bonded_stake": {
            "denom": "ustos",
            "amount": "100000"
        },
        "un_bonding_stake": {
            "denom": "ustos",
            "amount": "0"
        },
        "un_bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        }
    }
}
```

GRPC Command
```http request
grpcurl -plaintext -d '{"acc_addr":"stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv","query_type":"0" }' 127.0.0.1:9090 stratos.register.v1.Query.StakeByNode
```
Note:
```shell
query_type     = 0   query the staking info of both resource nodes or meta and nodes with this account address
query_type     = 1   query the staking info of only meta node with this account address
query_type     = 2   query the staking info of only resource node with this account address
```
Response:
```shell
{
  "stakingInfo": {
    "networkAddress": "stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv",
    "pubkey": {"@type":"/cosmos.crypto.ed25519.PubKey","key":"2OAeLO0+KrBkSxuFKU1ofJqGb4RtA8GpD8XCZlMYw2A="},
    "suspend": true,
    "status": "BOND_STATUS_BONDED",
    "tokens": "100000",
    "ownerAddress": "st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw",
    "description": {
      "moniker": "resource-node0"
    },
    "creationTime": "2022-06-15T14:27:21.985289548Z",
    "nodeType": 1,
    "bondedStake": {
      "denom": "ustos",
      "amount": "100000"
    },
    "unBondingStake": {
      "denom": "ustos",
      "amount": "0"
    },
    "unBondedStake": {
      "denom": "ustos",
      "amount": "0"
    }
  }
}
```
</details>
<br>

#### -[`update-resource-node`](#-update-resource-node)
Update a resource node info
```shell
Usage:
  stchaind tx register update-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string        Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                      help for update-resource-node
      --identity string           The (optional) identity signature (ex. UPort or Keybase)
      --keyring-dir string        The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-address string    The address of the PP node
      --node-type uint32          The value of node_type is determined by the three node types (storage=4/database=2/computation=1) and their arbitrary combinations.
      --note string               Note to add a description to the transaction (previously --memo)
      --offline                   Offline mode (does not allow any online functionality
  -o, --output string             Output format (text|json) (default "json")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --sign-mode string          Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint       Set a block timeout height to prevent the tx from being committed past a certain height
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register update-resource-node --network-address=<resourceNode_address> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --moniker=<name of resource node> --node-type=<resource node type, int 1~7> --gas=auto
```

Example:
```shell
stchaind tx register update-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=testchain_1-1 --moniker=resource-nodeupdate --home=node/stchaind --node-type=7 --keyring-backend=test --gas=auto
```

Check if the new resource node info has been updated using the above three methods.

```http request
http://127.0.0.1:1317/register/staking/address/stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
```
Response:
```shell
{
    "height": "741",
    "result": {
        "network_address": "stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv",
        "pubkey": {
            "type": "tendermint/PubKeyEd25519",
            "value": "2OAeLO0+KrBkSxuFKU1ofJqGb4RtA8GpD8XCZlMYw2A="
        },
        "suspend": true,
        "status": 3,
        "tokens": "100000",
        "owner_address": "st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw",
        "description": {
            "moniker": "resource-nodeupdate",
            "identity": "",
            "website": "",
            "security_contact": "",
            "details": ""
        },
        "creation_time": "2022-06-15T14:27:21.985289548Z",
        "node_type": 7,
        "bonded_stake": {
            "denom": "ustos",
            "amount": "100000"
        },
        "un_bonding_stake": {
            "denom": "ustos",
            "amount": "0"
        },
        "un_bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        }
    }
}
```
</details>
<br>

#### -[`update-resource-node-stake`](#-update-resource-node-stake)
update resource node's stake
```shell
Usage:
  stchaind tx register update-resource-node-stake [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string       Fee account pays fees for the transaction instead of deducting from the signer
      --gas string               gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                     help for update-resource-node-stake
      --incr-stake string        Boolean indicator of increase/decrease of stake delta, true for increase and false for decrease
      --keyring-dir string       The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                   Use a connected Ledger device
      --network-address string   The address of the PP node
      --note string              Note to add a description to the transaction (previously --memo)
      --offline                  Offline mode (does not allow any online functionality
  -o, --output string            Output format (text|json) (default "json")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --sign-mode string         Choose sign mode (direct|amino-json), this is an advanced feature
      --stake-delta string       Stake change of coins to be made (always positive like 100000ustos)
      --timeout-height uint      Set a block timeout height to prevent the tx from being committed past a certain height
  -y, --yes                      Skip tx broadcasting prompt confirmation

  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register update-resource-node-stake --network-address=<resource_node_address> --from=<owner_address> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --stake-delta=<delta_amount> --incr-stake=<bool> --gas=auto
```
Example:
```shell
./stchaind tx register update-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=testchain_1-1 --moniker=resource-nodeupdate --home=node/stchaind --node-type=7 --keyring-backend=test --gas=auto
```

</details>
<br>


#### -[`remove-resource-node`](#-remove-resource-node)
remove a resource node
```shell
Usage:
  stchaind tx register remove-resource-node [flag] [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string       Fee account pays fees for the transaction instead of deducting from the signer
      --gas string               gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                     help for remove-resource-node
      --keyring-dir string       The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                   Use a connected Ledger device
      --network-address string   The address of the PP node
      --note string              Note to add a description to the transaction (previously --memo)
      --offline                  Offline mode (does not allow any online functionality
  -o, --output string            Output format (text|json) (default "json")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --sign-mode string         Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint      Set a block timeout height to prevent the tx from being committed past a certain height
  -y, --yes                      Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"

```
<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register remove-resource-node --network-address=<resource_node_address> --from=<owner_address> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
./stchaind tx register remove-resource-node  --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --keyring-backend=test --chain-id=testchain_1-1 --home=./node/stchaind  --gas=auto
```

Check the status update of the resource node
```http request
http://127.0.0.1:1317/register/staking/address/stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
```
Response:
```json
{
    "height": "1038",
    "result": {
        "network_address": "stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv",
        "pubkey": {
            "type": "tendermint/PubKeyEd25519",
            "value": "2OAeLO0+KrBkSxuFKU1ofJqGb4RtA8GpD8XCZlMYw2A="
        },
        "suspend": true,
        "status": 2,
        "tokens": "100000",
        "owner_address": "st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw",
        "description": {
            "moniker": "resource-nodeupdate",
            "identity": "",
            "website": "",
            "security_contact": "",
            "details": ""
        },
        "creation_time": "2022-06-15T14:27:21.985289548Z",
        "node_type": 7,
        "bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        },
        "un_bonding_stake": {
            "denom": "ustos",
            "amount": "100000"
        },
        "un_bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        }
    }
}
```
</details>
<br>


#### -[`create-meta-node`](#-create-meta-node)
Create a new meta node
```shell
Usage:
  stchaind tx register create-meta-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string        Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                      help for create-meta-node
      --identity string           The (optional) identity signature (ex. UPort or Keybase)
      --keyring-dir string        The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-address string    The address of the PP node
      --note string               Note to add a description to the transaction (previously --memo)
      --offline                   Offline mode (does not allow any online functionality
  -o, --output string             Output format (text|json) (default "json")
      --pubkey string             The resource node's Protobuf JSON encoded public key
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --sign-mode string          Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint       Set a block timeout height to prevent the tx from being committed past a certain height
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register create-meta-node --network-address=<network-address> --amount=<amount> --pubkey=<pubkey of meta node> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --moniker=<name of resource node --gas=auto
```
Example:
```shell
./stchaind tx register create-meta-node --network-address=stsds1faej5w4q6hgnt0ft598dlm408g4p747y4krwca --amount=100000ustos --pubkey=stsdspub1zcjduepqv7sj69c52rsdu5m8nk6tg4v5y8fh43w2hl9aa7mp3qgr9ym0feyshrc4wv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --home=./node/stchaind --keyring-backend=test --chain-id=testchain_1-1 --moniker=meta-nodetest --gas=auto
```
</details>
<br>

#### -[`meta-node-reg-vote`](#-meta-node-reg-vote)
vote for the registration of a new meta node

```shell
Usage:
  stchaind tx register meta-node-reg-vote [flags]

Flags:
  -a, --account-number uint                The account number of the signing account (offline mode only)
      --candidate-network-address string    (default "The network address of the candidate PP node")
      --candidate-owner-address string      (default "The owner address of the candidate PP node")
      --dry-run                            ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string                 Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                         gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only                      Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                               help for meta-node-reg-vote
      --keyring-dir string                 The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                             Use a connected Ledger device
      --note string                        Note to add a description to the transaction (previously --memo)
      --offline                            Offline mode (does not allow any online functionality
      --opinion                            Opinion of the vote for the registration of Meta node.
  -o, --output string                      Output format (text|json) (default "json")
  -s, --sequence uint                      The sequence number of the signing account (offline mode only)
      --sign-mode string                   Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint                Set a block timeout height to prevent the tx from being committed past a certain height
      --voter-network-address string        (default "The address of the PP node that made the vote.")
  -y, --yes                                Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

| :warning: A newly-created meta node needs 7 days by default to be voted by other active meta nodes |
|:--------------------------------------------------------------------------------------------------|

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register meta-node-reg-vote --candidate-network-address=<candidate-network-address> --candidate-owner-address=<candidate-owner-address> --opinion=<true|false> --voter-network-address=<voter-network-address> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
./stchaind tx register meta-node-reg-vote --candidate-network-address=stsds1faej5w4q6hgnt0ft598dlm408g4p747y4krwca --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --candidate-owner-address=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --opinion=true --voter-network-address=stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem --home=./node/stchaind --keyring-backend=test --chain-id=testchain_1-1 --gas=auto
```

</details>
<br>


#### -[`update-meta-node`](#-update-meta-node)
Update ma node info
```shell
Usage:
  stchaind tx register update-meta-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string        Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                      help for update-meta-node
      --identity string           The (optional) identity signature (ex. UPort or Keybase)
      --keyring-dir string        The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-address string    The address of the PP node
      --note string               Note to add a description to the transaction (previously --memo)
      --offline                   Offline mode (does not allow any online functionality
  -o, --output string             Output format (text|json) (default "json")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --sign-mode string          Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint       Set a block timeout height to prevent the tx from being committed past a certain height
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register update-meta-node --network-address<network-address> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --moniker=<name of meta node> --gas=auto
```
Example:
```shell
./stchaind tx register update-meta-node --network-address=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=testchain_1-1 --moniker=meta-node-update --home=node/stchaind --keyring-backend=test --gas=auto
```

</details>
<br>


#### -[`remove-meta-node`](#-remove-meta-node)
Remove an meta node
```shell
Usage:
  stchaind tx register remove-meta-node <meta_node_address> <owner_address> [flags]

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
  -h, --help                     help for remove-meta-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register remove-meta-node --network-address=<meta_node_address> --from=owner_address> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
$ ./stchaind tx register remove-meta-node  --network-address=stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --home=./node/stchaind --keyring-backend=test --chain-id=testchain_1-1 --gas=auto -y
```

Check if the meta node has been removed from the meta-node list using REST API
```http request
http://127.0.0.1:1317/register/address/stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem
```
Response:
```json
{
    "height": "78",
    "result": {
        "network_address": "stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem",
        "pubkey": {
            "type": "tendermint/PubKeyEd25519",
            "value": "vcP8DnaZaF8idz+IUUL5fZMD+SzaxyCQFb5BLAntv9c="
        },
        "suspend": false,
        "status": 2,
        "tokens": "1000000000000",
        "owner_address": "st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw",
        "description": {
            "moniker": "stMetaNode2",
            "identity": "",
            "website": "",
            "security_contact": "",
            "details": ""
        },
        "creation_time": "0001-01-01T00:00:00Z",
        "node_type": 0,
        "bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        },
        "un_bonding_stake": {
            "denom": "ustos",
            "amount": "1000000000000"
        },
        "un_bonded_stake": {
            "denom": "ustos",
            "amount": "0"
        }
    }
}
```
</details>
<br>

#### -[`update-meta-node-stake`](#-update-meta-node-stake)
update meta node's stake
```shell
Usage:
  stchaind tx register update-meta-node-stake [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string       Fee account pays fees for the transaction instead of deducting from the signer
      --gas string               gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                     help for update-meta-node-stake
      --incr-stake string        Boolean indicator of increase/decrease of stake delta, true for increase and false for decrease
      --keyring-dir string       The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                   Use a connected Ledger device
      --network-address string   The address of the PP node
      --note string              Note to add a description to the transaction (previously --memo)
      --offline                  Offline mode (does not allow any online functionality
  -o, --output string            Output format (text|json) (default "json")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --sign-mode string         Choose sign mode (direct|amino-json), this is an advanced feature
      --stake-delta string       Stake change of coins to be made (always positive like 100000ustos)
      --timeout-height uint      Set a block timeout height to prevent the tx from being committed past a certain height
  -y, --yes                      Skip tx broadcasting prompt confirmation

  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx register update-meta-node-stake --network-address=<meta_node_address> --from=<owner_address> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --stake-delta=<delta_amount> --incr-stake=<true|false> --gas=auto
```
Example:
```shell
./stchaind tx register update-meta-node-stake --network-address=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=testchain_1-1 --keyring-backend=test --home=./node/stchaind --gas=auto --stake-delta=100ustos --incr-stake=true
```

</details>
<br>

### Queries

#### [`get-resource-nodes`](#get-resource-nodes)
Query details about an individual resource node by its network address
```shell
Usage:
  stchaind query register get-resource-node [flags]

Flags:
      --height int               Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                     help for get-resource-node
      --network-address string   The address of the PP node
  -o, --output string            Output format (text|json) (default "text"
```

<details>
  <summary><b>Example</b></summary>

Query by network-address:
```shell
stchaind query register get-resource-node --network-address=<resource_node_address>
```
Example:
```shell
./stchaind query register get-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv
```

</details>
<br>

#### [`get-meta-nodes`](#get-meta-nodes)
Query all meta nodes by network id or moniker
```shell
Usage:
  stchaind query register get-meta-node [flags]

Flags:
      --height int               Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                     help for get-meta-node
      --network-address string   The address of the PP node
  -o, --output string            Output format (text|json) (default "text")

```
<details>
  <summary><b>Example</b></summary>

Query by network address:
```shell
stchaind query register get-meta-nodes --network-address=<meta_node_address>
```
Example:
```shell
./stchaind query register get-meta-node --network-address=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh
```

</details>
<br>

#### [`get-resource-count`](#get-resource-count)
Query the total number of bonded resource nodes

```shell
Usage:
  stchaind query register get-resource-count [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for get-resource-count
  -o, --output string   Output format (text|json) (default "text")

```
<details>
  <summary><b>Example</b></summary>

Example:
```shell
./stchaind query register get-resource-count --home=./node/stchaind
number: "2"
```

</details>
<br>


#### [`get-meta-count`](#get-meta-count)
Query the total number of bonded meta nodes

```shell
Usage:
  stchaind query register get-meta-count [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for get-meta-count
  -o, --output string   Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

Example:
```shell
./stchaind query register get-meta-count --home=./node/stchaind
number: "4"
```

</details>
<br>


#### [`register-params`](#register-params)
Query values set as register parameters

```shell
Usage:
  stchaind query register params [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for params
  -o, --output string   Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

Example:
```shell
./stchaind query register params
bond_denom: ustos
max_entries: 16
unbonding_completion_time: 60s
unbonding_threashold_time: 180s
```

</details>
<br>

***

## Sds Module

### Transactions

#### -[`upload`](#-upload)
Create and sign a file upload tx

```shell
Usage:
  stchaind tx sds upload [flags]

Flags:
  -a, --account-number uint   The account number of the signing account (offline mode only)
      --dry-run               ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string    Fee account pays fees for the transaction instead of deducting from the signer
      --file-hash string      The hash of uploaded file
      --gas string            gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only         Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                  help for upload
      --keyring-dir string    The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                Use a connected Ledger device
      --note string           Note to add a description to the transaction (previously --memo)
      --offline               Offline mode (does not allow any online functionality
  -o, --output string         Output format (text|json) (default "json")
      --reporter string       The reporter address of meta node that reported the file
  -s, --sequence uint         The sequence number of the signing account (offline mode only)
      --sign-mode string      Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint   Set a block timeout height to prevent the tx from being committed past a certain height
      --uploader string       The owner address of resource node that uploaded the file
  -y, --yes                   Skip tx broadcasting prompt confirmation

  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx sds upload --file-hash=<file hash> --uploader=<file uploader, owner address of resource node> --reporter=<file reporter, meta node address> --from=<Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
 ./stchaind tx sds upload --file-hash=001A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --reporter=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=user0 --home=./node/stchaind --chain-id=testchain_1-1 --keyring-backend=test --gas=auto -y
```
</details>
<br>

#### -[`prepay`](#-prepay)
Create and sign a prepay tx
```shell
Usage:
  stchaind tx sds prepay [from_address] [coins] [flags]

Flags:
  -a, --account-number uint   The account number of the signing account (offline mode only)
      --dry-run               ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string    Fee account pays fees for the transaction instead of deducting from the signer
      --gas string            gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only         Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                  help for prepay
      --keyring-dir string    The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                Use a connected Ledger device
      --note string           Note to add a description to the transaction (previously --memo)
      --offline               Offline mode (does not allow any online functionality
  -o, --output string         Output format (text|json) (default "json")
  -s, --sequence uint         The sequence number of the signing account (offline mode only)
      --sign-mode string      Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint   Set a block timeout height to prevent the tx from being committed past a certain height
  -y, --yes                   Skip tx broadcasting prompt confirmation

  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx sds prepay <from_address, Name|address of private key> <coins> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
 ./stchaind tx sds prepay user0 9000000000000ustos --home=./node/stchaind --chain-id=testchain_1-1 --keyring-backend=test --gas=auto -y
```
</details>
<br>

### Queries:

#### [`upload`](#upload)
Query uploaded file info by hash
```shell
Usage:
  stchaind query sds upload [file_hash] [flags]

Flags:
      --count-total       count total number of records in upload to query for
      --height int        Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help              help for upload
      --limit uint        pagination limit of upload to query for (default 100)
      --offset uint       pagination offset of upload to query for
  -o, --output string     Output format (text|json) (default "text")
      --page uint         pagination page of upload to query for. This sets offset to a multiple of limit (default 1)
      --page-key string   pagination page-key of upload to query for
      --reverse           results are sorted in descending order
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaind query sds upload <file hash>
```
Example:
```shell
./stchaind query sds upload 001A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F
```
</details>
<br>


#### [`prepay`](#prepay)
Query balance of prepayment in volume Pool
```shell
Usage:
  stchaind query sds prepay [acct_addr] [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for prepay
  -o, --output string   Output format (text|json) (default "text")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaind query sds prepay <acct_addr>
```
Example:
```shell
./stchaind query sds prepay st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw
```
</details>
<br>

#### [`sds-params`](#sds-params)
Query values set as sds parameters

```shell
Usage:
  stchaind query sds params [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for params
  -o, --output string   Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

Example:
```shell
./stchaind query sds params
bond_denom: ustos
```

</details>
<br>

***

## Pot Module

### Transactions

#### -[`foundation-deposit`](#-foundation-deposit)
Deposit to foundation account
```shell
Usage:
  stchaind tx pot foundation-deposit [flags]

Flags:
  -a, --account-number uint   The account number of the signing account (offline mode only)
      --amount string         Amount of coins to withdraw
      --dry-run               ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string    Fee account pays fees for the transaction instead of deducting from the signer
      --gas string            gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only         Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                  help for foundation-deposit
      --keyring-dir string    The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                Use a connected Ledger device
      --note string           Note to add a description to the transaction (previously --memo)
      --offline               Offline mode (does not allow any online functionality
  -o, --output string         Output format (text|json) (default "json")
  -s, --sequence uint         The sequence number of the signing account (offline mode only)
      --sign-mode string      Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint   Set a block timeout height to prevent the tx from being committed past a certain height
  -y, --yes                   Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```
<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx pot foundation-deposit --amount=<amount> --from=<from_address, Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
$ ./stchaind tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --chain-id=test-chain-localnet --keyring-backend=test --home=./node/stchaind --gas=auto
```
</details>
<br>

#### -[`report`](#-report)
Create and sign a pot volume report tx
```shell
Usage:
  stchaind tx pot report [flags]

Flags:
  -a, --account-number uint     The account number of the signing account (offline mode only)
      --dry-run                 ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --epoch string            the epoch when this PoT message reported.
      --fee-account string      Fee account pays fees for the transaction instead of deducting from the signer
      --gas string              gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only           Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                    help for report
      --keyring-dir string      The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                  Use a connected Ledger device
      --note string             Note to add a description to the transaction (previously --memo)
      --offline                 Offline mode (does not allow any online functionality
  -o, --output string           Output format (text|json) (default "json")
      --reference string         the hash used as a reference to this PoT report
      --reporter-addr string    the node address of reporter
  -s, --sequence uint           The sequence number of the signing account (offline mode only)
      --sign-mode string        Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint     Set a block timeout height to prevent the tx from being committed past a certain height
      --wallet-volumes string   a string of KEY-VALUE pairs. The KEY is 'wallet-volumes' and the VALUE is the proof of traffic of this wallet`
  -y, --yes                     Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```

<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx pot report --reporter-addr=<reporter-address, meta node> --epoch=<epoch> --reference=<reference> --wallet-volumes='[{"wallet_address":<wallet_address1>,"volume":<value1>}, {"wallet_address":<wallet_address2>,"volume":<value2>}, ...]' \ 
--from=<from_address, Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto -y
```
Example:
```shell
$ ./stchaind tx pot report --reporter-addr=st1fh6eayruwpq5u2r97tsvmdqwc8a25hgs6y8h60 --epoch=2017 \
--reference=20171FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F \
--wallet-volumes='[{"wallet_address":"st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz","volume":"500000"}, {"wallet_address":"st1se0hwymfz353xqj4nmxhrqz6g3qzeng5d9mjf4","volume":"500000"}]' \
 --from=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --chain-id=test-chain-localnet --keyring-backend=test --gas=auto -y
```
</details>
<br>

#### -[`withdraw`](#-withdraw)
withdraw POT reward
```shell

Usage:
  stchaind tx pot withdraw [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10ustos
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10ustos)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --target-address string    The target account where the money is deposited after withdraw
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
  
  In testing phase, --keyring-backend="test"
```
<details>
  <summary><b>Example</b></summary>


```shell
stchaind tx pot withdraw --amount=<amount to withdraw> --target-address=<wallet address of reciever> --from=<from_address, Name|address of private key> --chain-id=<current chain-id> --keyring-backend=<keyring's backend> --gas=auto
```
Example:
```shell
$ ./stchaind tx pot withdraw --amount=100rstos --target-address=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --from=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --chain-id=test-chain-localnet --keyring-backend=test --gas=auto
```
</details>
<br>

### Queries:

#### [`report`](#report)
Query volume report by epoch
```shell
Usage:
  stchaind query pot report [flags]

Flags:
      --epoch string    the epoch when this PoT message reported.
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for report
  -o, --output string   Output format (text|json) (default "text")
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaind query pot report --epoch=<epoch>
```
Example:
```shell
$./stchaind query pot report --epoch=1
```
</details>
<br>

#### [`pot-params`](#pot-params)
Query values set as pot parameters

```shell
Usage:
  stchaind query pot params [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for params
  -o, --output string   Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

Example:
```shell
./stchaind query pot params --home=./node/stchaind
bond_denom: ustos
mature_epoch: "2016"
mining_reward_params:
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "2000"
  mining_reward:
    amount: "80000000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "6000"
  total_mined_valve_end:
    amount: "16819200000000000"
    denom: utros
  total_mined_valve_start:
    amount: "0"
    denom: utros
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "1800"
  mining_reward:
    amount: "40000000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "6200"
  total_mined_valve_end:
    amount: "25228800000000000"
    denom: utros
  total_mined_valve_start:
    amount: "16819200000000000"
    denom: utros
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "1600"
  mining_reward:
    amount: "20000000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "6400"
  total_mined_valve_end:
    amount: "29433600000000000"
    denom: utros
  total_mined_valve_start:
    amount: "25228800000000000"
    denom: utros
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "1400"
  mining_reward:
    amount: "10000000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "6600"
  total_mined_valve_end:
    amount: "31536000000000000"
    denom: utros
  total_mined_valve_start:
    amount: "29433600000000000"
    denom: utros
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "1200"
  mining_reward:
    amount: "5000000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "6800"
  total_mined_valve_end:
    amount: "32587200000000000"
    denom: utros
  total_mined_valve_start:
    amount: "31536000000000000"
    denom: utros
- block_chain_percentage_in_ten_thousand: "2000"
  meta_node_percentage_in_ten_thousand: "1000"
  mining_reward:
    amount: "2500000000"
    denom: utros
  resource_node_percentage_in_ten_thousand: "7000"
  total_mined_valve_end:
    amount: "40000000000000000"
    denom: utros
  total_mined_valve_start:
    amount: "32587200000000000"
    denom: utros
reward_denom: utros

```

</details>
<br>



## [`Others`](#others)

#### `config`
Create or query an application CLI configuration file.
```shell
Usage:
  stchaind config <key> <value> [flags]

Flags:
      --get    print configuration value or its default if unset
  -h, --help   help for config
```
<details>
  <summary><b>Create Configuration Example</b></summary>

```shell
$ ./stchaind config keyring-backend local-test
  configuration saved to $HOME/.stchaind/config/client.toml
```
</details>
<br>

<details>
  <summary><b>Query Configuration Example</b></summary>

```shell
$ ./stchaind config keyring-backend
  test
```
</details>
<br>

***

#### `keys`
Keyring management commands. These keys may be in any format supported by the
Tendermint crypto library and can be used by light-clients, full nodes, or any other application
that needs to sign with a private key.
```shell
The keyring supports the following backends:

    os          Uses the operating system's default credentials store.
    file        Uses encrypted file-based keystore within the app's configuration directory.
                This keyring will request a password each time it is accessed, which may occur
                multiple times in a single command resulting in repeated password prompts.
    kwallet     Uses KDE Wallet Manager as a credentials management application.
    pass        Uses the pass command line utility to store and retrieve keys.
    test        Stores keys insecurely to disk. It does not prompt for a password to be unlocked
                and it should be use only for testing purposes.

kwallet and pass backends depend on external tools. Refer to their respective documentation for more
information:
    KWallet     https://github.com/KDE/kwallet
    pass        https://www.passwordstore.org/

The pass backend requires GnuPG: https://gnupg.org/

Usage:
  stchaind keys [command]

Available Commands:
                        
                        
  add                   Add an encrypted private key (either newly generated or recovered), encrypt it, and save to <name> file
  delete                Delete the given keys
  export                Export private keys
  import                Import private keys into the local keybase
  list                  List all keys
  migrate               Migrate keys from the legacy (db-based) Keybase
  mnemonic              Compute the bip39 mnemonic for some input entropy
  parse                 Parse address from hex to bech32 and vice versa
  show                  Retrieve key information by name or address
  unsafe-export-eth-key **UNSAFE** Export an Ethereum private key
  unsafe-import-eth-key **UNSAFE** Import Ethereum private keys into the local keybase

Flags:
  -h, --help                 help for keys
      --keyring-dir string   The client Keyring directory; if omitted, the default 'home' directory will be used
      --output string        Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

Queries
```shell
stchaind keys list --chain-id=<current chain-id> --keyring-backend=<keyring's backend'>
```
Example:
```shell
$ ./stchaind keys list --home=./node/stchaind --chain-id=testchain_1-1 --keyring-backend=test
- name: user0
  type: local
  address: st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw
  pubkey: '{"@type":"/stratos.crypto.v1.ethsecp256k1.PubKey","key":"A/wF15Wd3ogCXstE7S4Zf3DA4KXb0W7exQhP004PLTi3"}'
  mnemonic: ""
- name: user1
  type: local
  address: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
  pubkey: '{"@type":"/stratos.crypto.v1.ethsecp256k1.PubKey","key":"AgnhB5EkHL8+jD0/zRDR11nIpfOirTRrjgCX6uibhmDW"}'
  mnemonic: ""
- name: user10
  type: local
  address: st1lkcrz3ktt2p7ppu9arglpqcn94pcdd9a9pmatf
  pubkey: '{"@type":"/stratos.crypto.v1.ethsecp256k1.PubKey","key":"A2sZ2Z9BU9oDELC06Gj8Lfc5UycxTaPux3sEIq8sIzSW"}'
  mnemonic: ""
- name: user2
  type: local
  address: st16czjk2ym0prgvy4gl970t84vrp96s5kayfqmf2
  pubkey: '{"@type":"/stratos.crypto.v1.ethsecp256k1.PubKey","key":"AwfcJTOVWdx6ai61cy8VGJ1SdWHzwm2CCmr/+PwSpFeR"}'
  mnemonic: ""
- name: user3
  type: local
  address: st17patveqxcq42rguc7nayr2g3jtawpzvhfmmumt
  pubkey: '{"@type":"/stratos.crypto.v1.ethsecp256k1.PubKey","key":"AtFxbuB4s+2SYzImGPIBwe0H0mKCXbIPu1T63OvbgE/3"}'
  mnemonic: ""
```
</details>
<br>

***

#### `status`
Query remote node for status.
```shell
Usage:
  stchaind status [flags]

Flags:
  -h, --help   help for status
```
<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind status
    {
    "NodeInfo": {
        "protocol_version": {
            "p2p": "8",
            "block": "11",
            "app": "0"
        },
        "id": "b5f37edfa749974c6db3697753825df603750820",
        "listen_addr": "tcp://0.0.0.0:26656",
        "network": "testchain_1-1",
        "version": "0.34.19",
        "channels": "40202122233038606100",
        "moniker": "node",
        "other": {
            "tx_index": "on",
            "rpc_address": "tcp://127.0.0.1:26657"
        }
    },
    "SyncInfo": {
        "latest_block_hash": "6D663CB07A14400D6405FDE8C3DB628BBEAE02B94DDF13DD2995EC8A90963C4B",
        "latest_app_hash": "47647D02C17A2B517A561AFB42A5867140B8B743C1E11BB00FF3F1564291489D",
        "latest_block_height": "1461",
        "latest_block_time": "2022-06-26T16:16:35.029985578Z",
        "earliest_block_hash": "AC57C9FB621B8F2C5BE1869FC8C1793CF247A2B6833734F0120F87262B899706",
        "earliest_app_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
        "earliest_block_height": "1",
        "earliest_block_time": "2022-05-26T20:09:19.421726829Z",
        "catching_up": false
    },
    "ValidatorInfo": {
        "Address": "9C9810AF31EA8D8A413120423405147D5BC7DF1E",
        "PubKey": {
            "type": "tendermint/PubKeyEd25519",
            "value": "JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg="
        },
        "VotingPower": "500000"
    }
}
```
</details>
<br>

***

#### `version`
Print the application binary version information
```shell
Usage:
  stchaind version [flags]

Flags:
  -h, --help            help for version
      --long            Print long version information
  -o, --output string   Output format (text|json) (default "text")
```
<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind version --chain-id=test-chain-localnet
  v0.7.0
```
</details>
<br>

***


#### [`account`](#account)
Query for account by address.
```shell
Usage:
  stchaind query account [address] [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for account
  -o, --output string   Output format (text|json) (default "text")
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind query account st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw

'@type': /stratos.types.v1.EthAccount
base_account:
  account_number: "0"
  address: st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw
  pub_key:
    '@type': /stratos.crypto.v1.ethsecp256k1.PubKey
    key: A/wF15Wd3ogCXstE7S4Zf3DA4KXb0W7exQhP004PLTi3
  sequence: "4"
code_hash: 0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470
```
</details>
<br>

#### [`tendermint-validator-set`](#tendermint-validator-set)
Get the full tendermint validator set at given height
```shell
Usage:
  stchaind query tendermint-validator-set [height] [flags]

Flags:
  -h, --help        help for tendermint-validator-set
      --limit int   Query number of results returned per page (default 100)
      --page int    Query a specific page of paginated results (default 1)
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind query tendermint-validator-set 1
block_height: "1"
total: "1"
validators:
- address: stvalcons1njvppte3a2xc5sf3ypprgpg504du0hc72cgt7a
  proposer_priority: "0"
  pub_key:
    type: tendermint/PubKeyEd25519
    value: JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg=
  voting_power: "500000"
```
</details>
<br>

#### [`block`](#block)
Get verified data for a block at given height.
```shell
Usage:
  stchaind query block [height] [flags]

Flags:
  -h, --help   help for block

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaind query block <height> --chain-id=<current chain-id>
```
Example:
```shell
$ ./stchaind query block  1530 --chain-id=testchain_1-1
  {
    "block_id": {
        "hash": "55F7052CC5C50C854B68436A444E0A61CB68AF9905B8EA7F176C070FBFE1AEDC",
        "parts": {
            "total": 1,
            "hash": "B85C71EC7FDA3799687A60477CB2B7294150207AD37ED7993C9046DBF9B2C90C"
        }
    },
    "block": {
        "header": {
            "version": {
                "block": "11"
            },
            "chain_id": "testchain_1-1",
            "height": "1530",
            "time": "2022-06-26T16:22:21.710064031Z",
            "last_block_id": {
                "hash": "C2232E1584929E9CEFD5F7C4132F82FB9C6531B5C088D07CD4A6A5F33CD54999",
                "parts": {
                    "total": 1,
                    "hash": "5E5593F3C1B539EB2887153B7AAA38D015A7EB65DC9CEEEB68CD018C677E5EE5"
                }
            },
            "last_commit_hash": "7175FA8B17325A619E9ABD397EAF79CB22CABB81F4AAF7BD1FCA5D08DF7A8D2F",
            "data_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "validators_hash": "2AB492CD7AD9DCFB6CA7CE4431F1B76E1B3BA1B465BEF272CCE79F1E69786170",
            "next_validators_hash": "2AB492CD7AD9DCFB6CA7CE4431F1B76E1B3BA1B465BEF272CCE79F1E69786170",
            "consensus_hash": "048091BC7DDC283F77BFBF91D73C44DA58C3DF8A9CBC867405D8B7F3DAADA22F",
            "app_hash": "017A92D035B9F7F56C551824295296DEB21913C750779C5486B13C596E4D50E1",
            "last_results_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "evidence_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
            "proposer_address": "9C9810AF31EA8D8A413120423405147D5BC7DF1E"
        },
        "data": {
            "txs": null
        },
        "evidence": {
            "evidence": null
        },
        "last_commit": {
            "height": "1529",
            "round": 0,
            "block_id": {
                "hash": "C2232E1584929E9CEFD5F7C4132F82FB9C6531B5C088D07CD4A6A5F33CD54999",
                "parts": {
                    "total": 1,
                    "hash": "5E5593F3C1B539EB2887153B7AAA38D015A7EB65DC9CEEEB68CD018C677E5EE5"
                }
            },
            "signatures": [
                {
                    "block_id_flag": 2,
                    "validator_address": "9C9810AF31EA8D8A413120423405147D5BC7DF1E",
                    "timestamp": "2022-06-26T16:22:21.710064031Z",
                    "signature": "scbK97iJW8522SiyMkzqq78v7AL9u30CpWTH9G7DDp2nN++pnXGd2FHmGjw2HtBv37ZtaQ8zq88qkSnzxMc9DA=="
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
to each module's documentation for the full set of events to query for. Each module
documents its respective events under 'xx_events.md'.

```shell
Usage:
  stchaind query txs [flags]

Flags:
      --events string   list of transaction events in the form of {eventType}.{eventAttribute}={value}
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for txs
      --limit int       Query number of transactions results per page returned (default 30)
  -o, --output string   Output format (text|json) (default "text")
      --page int        Query a specific page of paginated results (default 1)

Example:
$ <appd> query txs --events 'message.sender=cosmos1...&message.action=withdraw_delegator_reward' --page 1 --limit 30
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind query txs --events 'message.sender=st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k' --chain-id=test-chain-localnet --limit=20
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
Example:
$ <appd> query tx <hash>
$ <appd> query tx --type=acc_seq <addr>/<sequence>
$ <appd> query tx --type=signature <sig1_base64>,<sig2_base64...>

Usage:
  stchaind query tx --type=[hash|acc_seq|signature] [hash|acc_seq|signature] [flags]

Flags:
      --height int      Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help            help for tx
  -o, --output string   Output format (text|json) (default "text")
      --type string     The type to be used when querying tx, can be one of "hash", "acc_seq", "signature" (default "hash")
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind query tx 7024851D3A38EC07C7E7A214BDA9244CEDBD06238E7645F8FA9B764CFF9D3433
code: 0
codespace: ""
data: 0A1E0A1C2F636F736D6F732E62616E6B2E763162657461312E4D736753656E64
events:
- attributes:
  - index: true
    key: ZmVl
    value: null
  type: tx
- attributes:
  - index: true
    key: YWNjX3NlcQ==
    value: c3QxZHoyMGRtaGprdWMydHVyM2FtZ2w4dDQ1dzgwN2E2NDBsZWg4cDAvMA==
  type: tx
- attributes:
  - index: true
    key: c2lnbmF0dXJl
    value: QTNrVlRLZldRbm5yei9nVjVxV1kvVllXMHdReFNOc09Td28rajNsOFViMFcvTjRiS3p6S0Z6VDNZQ3FIb2l6T0xPaEZzSmFrejAzdmhoU1lvMURHL1FFPQ==
  type: tx
- attributes:
  - index: true
    key: YWN0aW9u
    value: L2Nvc21vcy5iYW5rLnYxYmV0YTEuTXNnU2VuZA==
  type: message
- attributes:
  - index: true
    key: c3BlbmRlcg==
    value: c3QxZHoyMGRtaGprdWMydHVyM2FtZ2w4dDQ1dzgwN2E2NDBsZWg4cDA=
  - index: true
    key: YW1vdW50
    value: MTAwMDAwMDAwdXN0b3M=
  type: coin_spent
- attributes:
  - index: true
    key: cmVjZWl2ZXI=
    value: c3QxMjN3dW41bG53ZXJkcnQwbWsydXh0dXNnYXdwZnIyMjhhMHNzZWc=
  - index: true
    key: YW1vdW50
    value: MTAwMDAwMDAwdXN0b3M=
  type: coin_received
- attributes:
  - index: true
    key: cmVjaXBpZW50
    value: c3QxMjN3dW41bG53ZXJkcnQwbWsydXh0dXNnYXdwZnIyMjhhMHNzZWc=
  - index: true
    key: c2VuZGVy
    value: c3QxZHoyMGRtaGprdWMydHVyM2FtZ2w4dDQ1dzgwN2E2NDBsZWg4cDA=
  - index: true
    key: YW1vdW50
    value: MTAwMDAwMDAwdXN0b3M=
  type: transfer
- attributes:
  - index: true
    key: c2VuZGVy
    value: c3QxZHoyMGRtaGprdWMydHVyM2FtZ2w4dDQ1dzgwN2E2NDBsZWg4cDA=
  type: message
- attributes:
  - index: true
    key: bW9kdWxl
    value: YmFuaw==
  type: message
gas_used: "400592"
gas_wanted: "443096"
height: "1619"
info: ""
logs:
- events:
  - attributes:
    - key: receiver
      value: st123wun5lnwerdrt0mk2uxtusgawpfr228a0sseg
    - key: amount
      value: 100000000ustos
    type: coin_received
  - attributes:
    - key: spender
      value: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
    - key: amount
      value: 100000000ustos
    type: coin_spent
  - attributes:
    - key: action
      value: /cosmos.bank.v1beta1.MsgSend
    - key: sender
      value: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
    - key: module
      value: bank
    type: message
  - attributes:
    - key: recipient
      value: st123wun5lnwerdrt0mk2uxtusgawpfr228a0sseg
    - key: sender
      value: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
    - key: amount
      value: 100000000ustos
    type: transfer
  log: ""
  msg_index: 0
raw_log: '[{"events":[{"type":"coin_received","attributes":[{"key":"receiver","value":"st123wun5lnwerdrt0mk2uxtusgawpfr228a0sseg"},{"key":"amount","value":"100000000ustos"}]},{"type":"coin_spent","attributes":[{"key":"spender","value":"st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0"},{"key":"amount","value":"100000000ustos"}]},{"type":"message","attributes":[{"key":"action","value":"/cosmos.bank.v1beta1.MsgSend"},{"key":"sender","value":"st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0"},{"key":"module","value":"bank"}]},{"type":"transfer","attributes":[{"key":"recipient","value":"st123wun5lnwerdrt0mk2uxtusgawpfr228a0sseg"},{"key":"sender","value":"st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0"},{"key":"amount","value":"100000000ustos"}]}]}]'
timestamp: "2022-06-26T16:29:49Z"
tx:
  '@type': /cosmos.tx.v1beta1.Tx
  auth_info:
    fee:
      amount: []
      gas_limit: "443096"
      granter: ""
      payer: ""
    signer_infos:
    - mode_info:
        single:
          mode: SIGN_MODE_DIRECT
      public_key:
        '@type': /stratos.crypto.v1.ethsecp256k1.PubKey
        key: AgnhB5EkHL8+jD0/zRDR11nIpfOirTRrjgCX6uibhmDW
      sequence: "0"
  body:
    extension_options: []
    memo: ""
    messages:
    - '@type': /cosmos.bank.v1beta1.MsgSend
      amount:
      - amount: "100000000"
        denom: ustos
      from_address: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
      to_address: st123wun5lnwerdrt0mk2uxtusgawpfr228a0sseg
    non_critical_extension_options: []
    timeout_height: "0"
  signatures:
  - A3kVTKfWQnnrz/gV5qWY/VYW0wQxSNsOSwo+j3l8Ub0W/N4bKzzKFzT3YCqHoizOLOhFsJakz03vhhSYo1DG/QE=
txhash: 7024851D3A38EC07C7E7A214BDA9244CEDBD06238E7645F8FA9B764CFF9D3433

```
</details>
<br>
