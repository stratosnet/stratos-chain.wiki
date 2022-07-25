# Overview

This document is the second part of `stchaind` commands for Stratos Chain.

* [`Bank`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part1)#bank-module)
* [`Distribution`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part1)#distribution-module)
* [`Gov`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part1)#gov-module)
* [`Slashing`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part1)#slashing-module)
* [`Staking`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part1)#staking-module)
* [`Register`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part2)#register-module)
* [`Sds`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part2)#sds-module)
* [`Pot`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part2)#pot-module)
* [`Tendermint`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part2)#tendermint)
* [`Others`](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(part2)#others)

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
stchaind tx register create-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --amount=100000ustos --pubkey=stsdspub1zcjduepqmrsput8d8c4tqeztrwzjjntg0jdgvmuyd5pur2g0chpxv5cccdsq4drddm --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=tropos-4 --keyring-backend=test --moniker=resource-node0 --node-type=1 --gas=auto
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
stchaind tx register update-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=tropos-4 --moniker=resource-nodeupdate --node-type=7 --keyring-backend=test --gas=auto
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
./stchaind tx register update-resource-node --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=tropos-4 --moniker=resource-nodeupdate --node-type=7 --keyring-backend=test --gas=auto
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
./stchaind tx register remove-resource-node  --network-address=stsds1gl9ywg6jdfdgcja70ffum4ectq4fmt26ay4znv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --keyring-backend=test --chain-id=tropos-4 --gas=auto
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
./stchaind tx register create-meta-node --network-address=stsds1faej5w4q6hgnt0ft598dlm408g4p747y4krwca --amount=100000ustos --pubkey=stsdspub1zcjduepqv7sj69c52rsdu5m8nk6tg4v5y8fh43w2hl9aa7mp3qgr9ym0feyshrc4wv --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --keyring-backend=test --chain-id=tropos-4 --moniker=meta-nodetest --gas=auto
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
./stchaind tx register meta-node-reg-vote --candidate-network-address=stsds1faej5w4q6hgnt0ft598dlm408g4p747y4krwca --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --candidate-owner-address=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --opinion=true --voter-network-address=stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem --keyring-backend=test --chain-id=tropos-4 --gas=auto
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
./stchaind tx register update-meta-node --network-address=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=tropos-4 --moniker=meta-node-update --keyring-backend=test --gas=auto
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
$ ./stchaind tx register remove-meta-node  --network-address=stsds13yakj2xgzzdfcw7kd5gtfcfv2k6sn5eg4vdfem --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --keyring-backend=test --chain-id=tropos-4 --gas=auto -y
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
./stchaind tx register update-meta-node-stake --network-address=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --chain-id=tropos-4 --keyring-backend=test --gas=auto --stake-delta=100ustos --incr-stake=true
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
./stchaind query register get-resource-count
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
./stchaind query register get-meta-count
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
 ./stchaind tx sds upload --file-hash=001A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st16uzr20lx072gexwjuvg94hz3t8y73u4085s9sw --reporter=stsds14c3em44vlh276cujnr2ez802uyjyeqrrsu9fuh --from=user0 --chain-id=tropos-4 --keyring-backend=test --gas=auto -y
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
 ./stchaind tx sds prepay user0 9000000000000ustos --chain-id=tropos-4 --keyring-backend=test --gas=auto -y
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
$ ./stchaind tx pot foundation-deposit --amount=400000000000000ustos --from=user0 --chain-id=tropos-4 --keyring-backend=test --gas=auto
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
 --from=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --chain-id=tropos-4 --keyring-backend=test --gas=auto -y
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
$ ./stchaind tx pot withdraw --amount=100rstos --target-address=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --from=st19nsx80gtknyukzy6p8z8009c3xptftgy2drxaz --chain-id=tropos-4 --keyring-backend=test --gas=auto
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

```shell
./stchaind query pot params 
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


## [`Tendermint`](#Tendermint)
Tendermint subcommands

```shell
Usage:
  stchaind tendermint [command]

Available Commands:
  reset-state      Remove all the data and WAL
  show-address     Shows this node's tendermint validator consensus address
  show-node-id     Show this node's ID
  show-validator   Show this node's tendermint validator info
  unsafe-reset-all (unsafe) Remove all the data and WAL, reset this node's validator to genesis state
  version          Print tendermint libraries' version
```

#### `show-address`
Shows this node's tendermint validator consensus address

```shell
Usage:
  stchaind tendermint show-address [flags]

Flags:
  -h, --help   help for show-address
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind tendermint show-address
  stvalcons1af0h3x04ejqkwh4f30ejnwunet3ffvqu942xvj
```
</details>
<br>

#### `show-node-id`
Show this node's ID

```shell
Usage:
  stchaind tendermint show-node-id [flags]

Flags:
  -h, --help   help for show-node-id
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind tendermint show-node-id
  f8e9d6c5874feb1e9441380eb8e189ba88238d80
```
</details>
<br>

#### `show-validator`
Show this node's tendermint validator info

```shell
Usage:
  stchaind tendermint show-validator [flags]

Flags:
  -h, --help   help for show-validator
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind tendermint show-validator
  {"@type":"/cosmos.crypto.ed25519.PubKey","key":"eYVLsz4XOB5HiadCpXxeUP48FTYrmFUGIe+hYv92E7I="}
```
</details>
<br>


#### `version`
Print protocols' and libraries' version numbers against which this app has been compiled

```shell
Usage:
  stchaind tendermint version [flags]

Flags:
  -h, --help   help for version
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind tendermint version
  tendermint: 0.34.19
  abci: 0.17.0
  blockprotocol: 11
  p2pprotocol: 8
```
</details>
<br>

***


## [`Others`](#others)

### [`init nodes`](#init)
Initialize validator's and node's configuration files.

```shell
Usage:
  stchaind init [moniker] [flags]

Flags:
  -h, --help        help for init
  -o, --overwrite   overwrite the genesis.json file
      --recover     provide seed phrase to recover existing key instead of creating
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind init myNode
{
    "app_message": {
        "auth": {
            "accounts": [],
            "params": {
                "max_memo_characters": "256",
                "sig_verify_cost_ed25519": "590",
                "sig_verify_cost_secp256k1": "1000",
                "tx_sig_limit": "7",
                "tx_size_cost_per_byte": "10"
            }
        },
        "bank": {
            "send_enabled": true
        },
        "crisis": {
            "constant_fee": {
                "amount": "1000",
                "denom": "stake"
            }
        },
        "distribution": {
            "delegator_starting_infos": [],
            "delegator_withdraw_infos": [],
            "fee_pool": {
                "community_pool": []
            },
            "outstanding_rewards": [],
            "params": {
                "base_proposer_reward": "0.010000000000000000",
                "bonus_proposer_reward": "0.040000000000000000",
                "community_tax": "0.020000000000000000",
                "withdraw_addr_enabled": true
            },
            "previous_proposer": "",
            "validator_accumulated_commissions": [],
            "validator_current_rewards": [],
            "validator_historical_rewards": [],
            "validator_slash_events": []
        },
        "evidence": {
            "evidence": [],
            "params": {
                "max_evidence_age": "120000000000"
            }
        },
        "genutil": {
            "gentxs": []
        },
        "gov": {
            "deposit_params": {
                "max_deposit_period": "172800000000000",
                "min_deposit": [
                    {
                        "amount": "10000000",
                        "denom": "stake"
                    }
                ]
            },
            "deposits": null,
            "proposals": null,
            "starting_proposal_id": "1",
            "tally_params": {
                "quorum": "0.334000000000000000",
                "threshold": "0.500000000000000000",
                "veto": "0.334000000000000000"
            },
            "votes": null,
            "voting_params": {
                "voting_period": "172800000000000"
            }
        },
        "mint": {
            "minter": {
                "annual_provisions": "0.000000000000000000",
                "inflation": "0.130000000000000000"
            },
            "params": {
                "blocks_per_year": "6311520",
                "goal_bonded": "0.670000000000000000",
                "inflation_max": "0.200000000000000000",
                "inflation_min": "0.070000000000000000",
                "inflation_rate_change": "0.130000000000000000",
                "mint_denom": "stake"
            }
        },
        "params": null,
        "pot": {
            "params": {
                "bond_denom": "ustos",
                "mature_epoch": "2016",
                "mining_reward_params": [
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "2000",
                        "mining_reward": "80000000000",
                        "resource_node_percentage_in_ten_thousand": "6000",
                        "total_mined_valve_end": "16819200000000000",
                        "total_mined_valve_start": "0"
                    },
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "1800",
                        "mining_reward": "40000000000",
                        "resource_node_percentage_in_ten_thousand": "6200",
                        "total_mined_valve_end": "25228800000000000",
                        "total_mined_valve_start": "16819200000000000"
                    },
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "1600",
                        "mining_reward": "20000000000",
                        "resource_node_percentage_in_ten_thousand": "6400",
                        "total_mined_valve_end": "29433600000000000",
                        "total_mined_valve_start": "25228800000000000"
                    },
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "1400",
                        "mining_reward": "10000000000",
                        "resource_node_percentage_in_ten_thousand": "6600",
                        "total_mined_valve_end": "31536000000000000",
                        "total_mined_valve_start": "29433600000000000"
                    },
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "1200",
                        "mining_reward": "5000000000",
                        "resource_node_percentage_in_ten_thousand": "6800",
                        "total_mined_valve_end": "32587200000000000",
                        "total_mined_valve_start": "31536000000000000"
                    },
                    {
                        "block_chain_percentage_in_ten_thousand": "2000",
                        "meta_node_percentage_in_ten_thousand": "1000",
                        "mining_reward": "2500000000",
                        "resource_node_percentage_in_ten_thousand": "7000",
                        "total_mined_valve_end": "40000000000000000",
                        "total_mined_valve_start": "32587200000000000"
                    }
                ]
            }
        },
        "register": {
            "indexing_nodes": null,
            "initial_uoz_price": "0.001000000000000000",
            "last_indexing_node_stakes": null,
            "last_resource_node_stakes": null,
            "params": {
                "bond_denom": "ustos",
                "max_entries": 16,
                "unbonding_completion_time": "1209600000000000",
                "unbonding_threashold_time": "15552000000000000"
            },
            "resource_nodes": null
        },
        "sds": {},
        "slashing": {
            "missed_blocks": {},
            "params": {
                "downtime_jail_duration": "600000000000",
                "min_signed_per_window": "0.500000000000000000",
                "signed_blocks_window": "100",
                "slash_fraction_double_sign": "0.050000000000000000",
                "slash_fraction_downtime": "0.010000000000000000"
            },
            "signing_infos": {}
        },
        "staking": {
            "delegations": null,
            "exported": false,
            "last_total_power": "0",
            "last_validator_powers": null,
            "params": {
                "bond_denom": "stake",
                "historical_entries": 0,
                "max_entries": 7,
                "max_validators": 100,
                "unbonding_time": "1814400000000000"
            },
            "redelegations": null,
            "unbonding_delegations": null,
            "validators": null
        },
        "supply": {
            "supply": []
        },
        "upgrade": {}
    },
    "chain_id": "test-chain",
    "gentxs_dir": "",
    "moniker": "node",
    "node_id": "c0e7ae38967680e8500d364ee0a84c2054e25822"
}
```
</details>
<br>

***

### [`start st-chain`](#start)

Run the full node application with Tendermint in or out of process. By
default, the application will run with Tendermint in process.

Pruning options can be provided via the '--pruning' flag or alternatively with '--pruning-keep-recent',
'pruning-keep-every', and 'pruning-interval' together.

For '--pruning' the options are as follows:

default: the last 100 states are kept in addition to every 500th state; pruning at 10 block intervals
nothing: all historic states will be saved, nothing will be deleted (i.e. archiving node)
everything: all saved states will be deleted, storing only the current state; pruning at 10 block intervals
custom: allow pruning options to be manually specified through 'pruning-keep-recent', 'pruning-keep-every', and 'pruning-interval'

Node halting configurations exist in the form of two flags: '--halt-height' and '--halt-time'. During
the ABCI Commit phase, the node will check if the current block height is greater than or equal to
the halt-height or if the current block time is greater than or equal to the halt-time. If so, the
node will attempt to gracefully shutdown and the block will not be committed. In addition, the node
will not be able to commit subsequent blocks.

For profiling and benchmarking purposes, CPU profiling can be enabled via the '--cpu-profile' flag
which accepts a path for the resulting pprof file.

```shell
Usage:
  stchaind start [flags]

Flags:
      --abci string                                     specify abci transport (socket | grpc) (default "socket")
      --address string                                  Listen address (default "tcp://0.0.0.0:26658")
      --api.enable                                      Defines if Cosmos-sdk REST server should be enabled
      --api.enabled-unsafe-cors                         Defines if CORS should be enabled (unsafe - use it at your own risk)
      --consensus.create_empty_blocks                   set this to false to only produce blocks when there are txs or when the AppHash changes (default true)
      --consensus.create_empty_blocks_interval string   the possible interval between empty blocks (default "0s")
      --consensus.double_sign_check_height int          how many blocks to look back to check existence of the node's consensus votes before joining consensus
      --cpu-profile string                              Enable CPU profiling and write to the provided file
      --db_backend string                               database backend: goleveldb | cleveldb | boltdb | rocksdb | badgerdb (default "goleveldb")
      --db_dir string                                   database directory (default "data")
      --evm.max-tx-gas-wanted uint                      the gas wanted for each eth tx returned in ante handler in check tx mode (default 500000)
      --evm.tracer string                               the EVM tracer type to collect execution traces from the EVM transaction execution (json|struct|access_list|markdown)
      --fast_sync                                       fast blockchain syncing (default true)
      --genesis_hash bytesHex                           optional SHA-256 hash of the genesis file
      --grpc-web.address string                         The gRPC-Web server address to listen on (default "0.0.0.0:9091")
      --grpc-web.enable                                 Define if the gRPC-Web server should be enabled. (Note: gRPC must also be enabled.) (default true)
      --grpc.address string                             the gRPC server address to listen on (default "0.0.0.0:9090")
      --grpc.enable                                     Define if the gRPC server should be enabled (default true)
      --halt-height uint                                Block height at which to gracefully halt the chain and shutdown the node
      --halt-time uint                                  Minimum block time (in Unix seconds) at which to gracefully halt the chain and shutdown the node
  -h, --help                                            help for start
      --inter-block-cache                               Enable inter-block caching (default true)
      --inv-check-period uint                           Assert registered invariants every N blocks
      --json-rpc.address string                         the JSON-RPC server address to listen on (default "0.0.0.0:8545")
      --json-rpc.api strings                            Defines a list of JSON-RPC namespaces that should be enabled (default [eth,net,web3])
      --json-rpc.block-range-cap eth_getLogs            Sets the max block range allowed for eth_getLogs query (default 10000)
      --json-rpc.enable                                 Define if the gRPC server should be enabled (default true)
      --json-rpc.evm-timeout duration                   Sets a timeout used for eth_call (0=infinite) (default 5s)
      --json-rpc.filter-cap int32                       Sets the global cap for total number of filters that can be created (default 200)
      --json-rpc.gas-cap uint                           Sets a cap on gas that can be used in eth_call/estimateGas unit is ustos (0=infinite) (default 25000000)
      --json-rpc.http-idle-timeout duration             Sets a idle timeout for json-rpc http server (0=infinite) (default 2m0s)
      --json-rpc.http-timeout duration                  Sets a read/write timeout for json-rpc http server (0=infinite) (default 30s)
      --json-rpc.logs-cap eth_getLogs                   Sets the max number of results can be returned from single eth_getLogs query (default 10000)
      --json-rpc.txfee-cap float                        Sets a cap on transaction fee that can be sent via the RPC APIs (1 = default 1 ustos) (default 1)
      --json-rpc.ws-address string                      the JSON-RPC WS server address to listen on (default "0.0.0.0:8546")
      --min-retain-blocks uint                          Minimum block height offset during ABCI commit to prune Tendermint blocks
      --minimum-gas-prices string                       Minimum gas prices to accept for transactions; Any fee in a tx must meet this minimum (e.g. 0.01stos)
      --moniker string                                  node name (default "ubuntu")
      --p2p.laddr string                                node listen address. (0.0.0.0:0 means any interface, any port) (default "tcp://0.0.0.0:26656")
      --p2p.persistent_peers string                     comma-delimited ID@host:port persistent peers
      --p2p.pex                                         enable/disable Peer-Exchange (default true)
      --p2p.private_peer_ids string                     comma-delimited private peer IDs
      --p2p.seed_mode                                   enable/disable seed mode
      --p2p.seeds string                                comma-delimited ID@host:port seed nodes
      --p2p.unconditional_peer_ids string               comma-delimited IDs of unconditional peers
      --p2p.upnp                                        enable/disable UPNP port forwarding
      --priv_validator_laddr string                     socket address to listen on for connections from external priv_validator process
      --proxy_app string                                proxy app address, or one of: 'kvstore', 'persistent_kvstore', 'counter', 'e2e' or 'noop' for local testing. (default "tcp://127.0.0.1:26658")
      --pruning string                                  Pruning strategy (default|nothing|everything|custom) (default "default")
      --pruning-interval uint                           Height interval at which pruned heights are removed from disk (ignored if pruning is not 'custom')
      --pruning-keep-every uint                         Offset heights to keep on disk after 'keep-every' (ignored if pruning is not 'custom')
      --pruning-keep-recent uint                        Number of recent heights to keep on disk (ignored if pruning is not 'custom')
      --rpc.grpc_laddr string                           GRPC listen address (BroadcastTx only). Port required
      --rpc.laddr string                                RPC listen address. Port required (default "tcp://127.0.0.1:26657")
      --rpc.pprof_laddr string                          pprof listen address (https://golang.org/pkg/net/http/pprof)
      --rpc.unsafe                                      enabled unsafe rpc methods
      --state-sync.snapshot-interval uint               State sync snapshot interval
      --state-sync.snapshot-keep-recent uint32          State sync snapshot to keep (default 2)
      --tls.certificate-path string                     the cert.pem file path for the server TLS configuration
      --tls.key-path string                             the key.pem file path for the server TLS configuration
      --trace-store string                              Enable KVStore tracing to an output file
      --transport string                                Transport protocol: socket, grpc (default "socket")
      --unsafe-skip-upgrades ints                       Skip a set of upgrade heights to continue the old binary
      --with-tendermint                                 Run abci app embedded in-process with tendermint (default true)
      --x-crisis-skip-assert-invariants                 Skip x/crisis invariants check on startup
```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind start
```
Example:
```shell
$ ./stchaind start
11:40AM INF Unlocking keyring
11:40AM INF starting ABCI with Tendermint
11:40AM INF Starting multiAppConn service impl=multiAppConn module=proxy server=node
11:40AM INF Starting localClient service connection=query impl=localClient module=abci-client server=node
11:40AM INF Starting localClient service connection=snapshot impl=localClient module=abci-client server=node
11:40AM INF Starting localClient service connection=mempool impl=localClient module=abci-client server=node
11:40AM INF Starting localClient service connection=consensus impl=localClient module=abci-client server=node
11:40AM INF Starting EventBus service impl=EventBus module=events server=node
11:40AM INF Starting PubSub service impl=PubSub module=pubsub server=node
11:40AM INF Starting IndexerService service impl=IndexerService module=txindex server=node
11:40AM INF ABCI Handshake App Info hash="r�p=W\"��\x05v\x17K�\a �A?�/�����kĭ\x17W\x14}" height=2551 module=consensus protocol-version=0 server=node software-version=v0.8.0
11:40AM INF ABCI Replay Blocks appHeight=2551 module=consensus server=node stateHeight=2551 storeHeight=2551
11:40AM INF Completed ABCI Handshake - Tendermint and App are synced appHash="r�p=W\"��\x05v\x17K�\a �A?�/�����kĭ\x17W\x14}" appHeight=2551 module=consensus server=node
11:40AM INF Version info block=11 p2p=8 server=node tendermint_version=0.34.19
11:40AM INF This node is a validator addr=EA5F7899F5CC81675EA98BF329BB93CAE294B01C module=consensus pubKey=eYVLsz4XOB5HiadCpXxeUP48FTYrmFUGIe+hYv92E7I= server=node
11:40AM INF P2P Node ID ID=f8e9d6c5874feb1e9441380eb8e189ba88238d80 file=node/stchaind/config/node_key.json module=p2p server=node
11:40AM INF Adding persistent peers addrs=[] module=p2p server=node
11:40AM INF Adding unconditional peer ids ids=[] module=p2p server=node
11:40AM INF Add our address to book addr={"id":"f8e9d6c5874feb1e9441380eb8e189ba88238d80","ip":"0.0.0.0","port":26656} book=node/stchaind/config/addrbook.json module=p2p server=node
11:40AM INF Starting Node service impl=Node server=node
11:40AM INF Starting pprof server laddr=localhost:6060 server=node
11:40AM INF Starting RPC HTTP server on 127.0.0.1:26657 module=rpc-server server=node
11:40AM INF Starting P2P Switch service impl="P2P Switch" module=p2p server=node
11:40AM INF Starting Consensus service impl=ConsensusReactor module=consensus server=node
11:40AM INF Reactor  module=consensus server=node waitSync=false
11:40AM INF Starting State service impl=ConsensusState module=consensus server=node
11:40AM INF Starting baseWAL service impl=baseWAL module=consensus server=node wal=node/stchaind/data/cs.wal/wal
11:40AM INF Starting Group service impl=Group module=consensus server=node wal=node/stchaind/data/cs.wal/wal
11:40AM INF Starting TimeoutTicker service impl=TimeoutTicker module=consensus server=node
11:40AM INF Searching for height height=2552 max=0 min=0 module=consensus server=node wal=node/stchaind/data/cs.wal/wal
11:40AM INF Searching for height height=2551 max=0 min=0 module=consensus server=node wal=node/stchaind/data/cs.wal/wal
11:40AM INF Found height=2551 index=0 module=consensus server=node wal=node/stchaind/data/cs.wal/wal
11:40AM INF Catchup by replaying consensus messages height=2552 module=consensus server=node
11:40AM INF Replay: New Step height=2552 module=consensus round=0 server=node step=RoundStepNewHeight
11:40AM INF Replay: Done module=consensus server=node
11:40AM INF Starting Evidence service impl=Evidence module=evidence server=node
11:40AM INF Starting StateSync service impl=StateSync module=statesync server=node
11:40AM INF Starting PEX service impl=PEX module=pex server=node
11:40AM INF Starting AddrBook service book=node/stchaind/config/addrbook.json impl=AddrBook module=p2p server=node
11:40AM INF Starting Mempool service impl=Mempool module=mempool server=node
11:40AM INF Starting BlockchainReactor service impl=BlockchainReactor module=blockchain server=node
11:40AM INF Saving AddrBook to file book=node/stchaind/config/addrbook.json module=p2p server=node size=0
11:40AM INF Ensure peers module=pex numDialing=0 numInPeers=0 numOutPeers=0 numToDial=10 server=node
11:40AM INF No addresses to dial. Falling back to seeds module=pex server=node
11:40AM INF starting API server... server=api
11:40AM INF Starting RPC HTTP server on [::]:1317 server=api

...

```
</details>
<br>

*** 

### [`config`](#config)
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

### [`keys`](#keys)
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

```shell
$ ./stchaind keys list --chain-id=tropos-4 --keyring-backend=test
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

### [`status`](#status)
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

### [`version`](#version)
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
$ ./stchaind version 
  v0.8.0
```
</details>
<br>

***


### [`account`](#account)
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

***

### [`tendermint-validator-set`](#tendermint-validator-set)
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

***

### [`block`](#block)
Get verified data for a block at given height.
```shell
Usage:
  stchaind query block [height] [flags]

Flags:
  -h, --help   help for block

```

<details>
  <summary><b>Example</b></summary>

```shell
$ ./stchaind query block  1530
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

***

### [`txs`](#txs)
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
$ ./stchaind query txs --events 'message.sender=st1gtw399h9vfnekqsz3dg4n6mj0qgdpnh3c2n66k' --chain-id=tropos-4 --limit=20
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


***

### [`tx`](#tx)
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

***

### [`export`](#export)
Export state to JSON.

```shell
Usage:
  stchaind export [flags]

Flags:
      --for-zero-height              Export state to start at height zero (perform preproccessing)
      --height int                   Export state from a particular height (-1 means latest height) (default -1)
  -h, --help                         help for export
      --jail-allowed-addrs strings   Comma-separated list of operator addresses of jailed validators to unjail
```

<details>
  <summary><b>Example</b></summary>

`export` command:
```shell
stchaind export > dump.json
```
</details>
<br>
