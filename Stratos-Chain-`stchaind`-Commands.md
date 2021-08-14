## Overview

### [`gentx`](#gentx-Command)

### [`faucet`](#faucet-Command)

### [`debug`](#debug-Command)
* sub-commands: [`pubkey`](#pubkey)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`addr`](#addr)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`raw-bytes`](#raw-bytes)

### [`export`](#export-Command)

### [`version`](#version-Command)

### [`tendermint`](#tendermint-Command)
* sub-commands: [`show-node-id`](#show-node-id)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`show-validator`](#show-validator)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`show-address`](#show-address)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`version`](#-version)

<br>

***

### `gentx` Command
This command is an alias of the `create-validator` command.

```shell
It creates a genesis transaction to create a validator. 
The following default parameters are included: 
                    
        delegation amount:           100000000stake
        commission rate:             0.1
        commission max rate:         0.2
        commission max change rate:  0.01
        minimum self delegation:     1
```

```shell
Usage:
  stchaind gentx [flags]

Flags:
      --amount string                       Amount of coins to bond
      --commission-max-change-rate string   The maximum commission change rate percentage (per day)
      --commission-max-rate string          The maximum commission rate percentage
      --commission-rate string              The initial commission rate percentage
      --details string                      The validator's (optional) details
  -h, --help                                help for gentx
      --home-client string                  client's home directory (default "/home/hong/.stchaincli")
      --identity string                     The (optional) identity signature (ex. UPort or Keybase)
      --ip string                           The node's public IP (default "192.168.23.128")
      --keyring-backend string              Select keyring's backend (os|file|test) (default "os")
      --min-self-delegation string          The minimum self delegation required on the validator
      --name string                         name of private key with which to sign the gentx
      --node-id string                      The node's NodeID
      --output-document string              write the genesis transaction JSON document to the given file instead of the default location
      --pubkey string                       The Bech32 encoded PubKey of the validator
      --security-contact string             The validator's (optional) security contact email
      --website string                      The validator's (optional) website
      
Global Flags:
      --home string             directory for config and data (default "/home/hong/.stchaind")
      --inv-check-period uint   Assert registered invariants every N blocks
      --log_level string        Log level (default "main:info,state:info,*:error")
      --trace                   print out full stack trace on errors
```

<details>
    <summary><b>Example</b></summary>

Using `gentx` to create a validator consists of the following steps:

#### 1. Adding a new user(user6)
```shell
root@0ccf930ae06b:/stchaind# ./stchaincli keys add user6 --home=node6/stchaincli --chain-id=test-chain-localnet --keyring-backend=test

    - name: user6
      type: local
      address: st1nskjcyjwa23t2n2ls7fv0h9u6v60lc8nenly00
      pubkey: stpub1addwnpepqdvg04ngcwmr4gyzgjmzpydh2vle64e8q7md44dp59xmlunkjv475m3hz3q
      mnemonic: ""
      threshold: 0
      pubkeys: []
    
    
    **Important** write this mnemonic phrase in a safe place.
    It is the only way to recover your account if you ever forget your password.
    
    blur bullet camera orphan morning oil hair joy rule uphold vessel guitar symptom bleak permit aspect bitter assume chase cave afraid begin same between
```

#### 2. Getting a new validator pubkey
```shell
root@0ccf930ae06b:/stchaind# ./stchaind tendermint show-validator
  stvalconspub1zcjduepqvjnag73ktrfxmfeaedjdl5rkl5wwzfyxhfz32qy98jzqwykn4p5sas2k58
```    

#### 3. Charging the new user(`faucet` or `send`)

Please refer to [`faucet`](#faucet-Command) for more details.

sub-step-1:
```shell
root@eda33b7890d1:/stchaind# ./stchaind faucet --amt=100000000000 --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
I[2021-08-11|20:08:51.850] funding address:                             module=main addr=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
I[2021-08-11|20:08:51.850] Starting faucet...                           module=main 
I[2021-08-11|20:08:51.881] listen to [:26600]                           module=main 
```    

sub-step-2:
```shell
root@eda33b7890d1:/stchaind# curl -X POST http://127.0.0.1:26600/faucet/st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
``` 

output
```shell
Successfully send 100000000000ustos to st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 
```

#### 4. Checking account of the user6
```shell
root@0ccf930ae06b:/stchaind# ./stchaincli query account st1nskjcyjwa23t2n2ls7fv0h9u6v60lc8nenly00 --chain-id=test-chain-localnet --home=node/stchaincli
|
  address: st1nskjcyjwa23t2n2ls7fv0h9u6v60lc8nenly00
  coins:
  - denom: ustos
    amount: "100000000"
  public_key: ""
  account_number: 12
  sequence: 0
```

#### 5. Initiating the new `node6`
```shell
root@0ccf930ae06b:/stchaind# ./stchaind init "node6" --chain-id=test-chain-localnet --home=node6/stchaind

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
            "foundation_account": "",
            "initial_uoz_price": "10000000000",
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
            "last_indexing_node_stakes": null,
            "last_indexing_node_total_stake": "0",
            "last_resource_node_stakes": null,
            "last_resource_node_total_stake": "0",
            "params": {
                "bond_denom": "ustos"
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
    "chain_id": "test-chain-localnet",
    "gentxs_dir": "",
    "moniker": "node6",
    "node_id": "eec0a2740a70e163b2dad3783c4ec3eb1288c80e"
}
```

#### 6. Get the node id of the new validator `node6`
```shell
root@0ccf930ae06b:/stchaind# ./stchaind tendermint show-node-id --home=node4/stchaind
eec0a2740a70e163b2dad3783c4ec3eb1288c80e
```

#### 7. Adding the account info snippet of the new validator to `app_state.accounts` array in `build/node6/stchaind/config/genesis.json`.
   Copy `build/node0/stchaind/config/genesis.json`(or download the `genesis.json` file)
   to `build/node-X/stchaind/config/genesis.json` of each node.

Account info snippet:

```json
        {
          "type": "cosmos-sdk/Account",
          "value": {
            "address": "st1nskjcyjwa23t2n2ls7fv0h9u6v60lc8nenly00",
            "coins": [
              {
                "denom": "ustos",
                "amount": "100000000000"
              }
            ],
            "public_key": null,
            "account_number": "0",
            "sequence": "0"
          }
        }
```
#### 8. Changing `build/node6/stchaind/config/config.toml`

```shell
Line #16
moniker = "node6"

Line #175(cpoy from ./build/node0/stchaind/config/config.toml Line#175 or download the config.toml file)
persistent_peers = "03ba88d48c0edeebfa4a356b6fc6b42ed309bd2e@192.168.11.3:26656,82c7210ffed6df8ad26657ad864850b3b772766b@192.168.11.5:26656,cfecac54fe5934378abe8a067bf8c878e3d352e1@192.168.11.4:26656,e196bf5b3e3d583b48e214cf683b7763686187c8@192.168.11.2:26656"

Line #222
`private_peer_ids = "eec0a2740a70e163b2dad3783c4ec3eb1288c80e"    // run './stchaind tendermint show-node-id --home=node6/stchaind'
```

#### 9. Adding the following snippet to `./docker-compose.yml`

```yaml
  stchaind-node6:
    container_name: stchaind-node6
    image: "stratosnet/stchaind-node"
    environment:
      - ID=6
      - LOG=${LOG:-stchaind.log}
    ports:
      - "26670-26671:26656-26657"
    volumes:
      - ./build:/stchaind:Z
    networks:
      localnet:
        ipv4_address: 192.168.11.8
```

#### 10. Applying `gentx` command
```shell
root@0ccf930ae06b:/stchaind# ./stchaind gentx --name user6 --ip 192.168.11.8 --output-document gentxs/node6.json --amount 100000000ustos --home-client=node6/stchaincli --keyring-backend=test --node-id=eec0a2740a70e163b2dad3783c4ec3eb1288c80e --pubkey=stvalconspub1zcjduepqvjnag73ktrfxmfeaedjdl5rkl5wwzfyxhfz32qy98jzqwykn4p5sas2k58 --home=node6/stchaind
```
Output:
```shell
Genesis transaction written to "gentxs/node6.json"
```

#### 11. Restart the new `node6`
```shell
docker-compose up -d stchaind-node6
```

</details>

<br>

***

### `faucet` Command
This command is an alias of the `tx create-validator` command.

```shell
Usage:
  stchaind faucet [flags]

Flags:
      --amt string               amt to transfer in faucet
      --chain-id string          chain id
      --from string              from address
  -h, --help                     help for faucet
      --home-client string       client's home directory (default "/home/hong/.stchaincli")
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --to string                to address
```

<details>
  <summary><b>Example</b></summary>

Stratos-chain `faucet` cmd needs two steps to complete:

#### step-1:

Command:
```shell
stchaind faucet --amt=100000000000 --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
```

Output:
```shell
root@eda33b7890d1:/stchaind# ./stchaind faucet --amt=100000000000 --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh --home=node0/stchaincli --chain-id=test-chain-localnet --keyring-backend=test
I[2021-08-11|20:08:51.850] funding address:                             module=main addr=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
I[2021-08-11|20:08:51.850] Starting faucet...                           module=main 
I[2021-08-11|20:08:51.881] listen to [:26600]                           module=main 
```
In this step, the app created a REST server with port=26600 to receive any coins. 

#### step-2:
Open a new terminal and input the following HTTP request

Command:
```shell
curl -X POST http://127.0.0.1:26600/faucet/st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76
```

Output:
```shell
Successfully send 100000000000ustos to st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 
```
At the same time, in the first terminal(REST server terminal), we will get the confirmation info.
```shell
I[2021-08-11|20:11:50.379] get request from:                            module=main addr=st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76

I[2021-08-11|20:11:53.088] send                                         module=main addr=st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76 amount=100000000000ustos
```



</details>

<br>

***

### `debug` Command
Tool for helping with debugging your application.

```shell
Usage:
  stchaind debug [flags]
  stchaind debug [command]

Available Commands:
  pubkey      Decode a ED25519 pubkey from hex, base64, or bech32
  addr        Convert an address between hex and bech32
  raw-bytes   Convert raw bytes output (eg. [10 21 13 255]) to hex

Flags:
  -h, --help   help for debug
```

#### [`pubkey`](#pubkey)

Decode a pubkey from hex, base64, or bech32.

```shell
Usage:
  stchaind debug pubkey <pubkey> [flags]

Flags:
  -h, --help   help for pubkey
```

<details>
  <summary><code>pubkey</code>Example</summary>

Command:
```shell
stchaind debug pubkey hN3zeGx6LkZcq9lKL+YlakpZLPfGHLPJo2SgrQgDFcs=
```

Output:
```shell
root@0e79f3370814:/stchaind# ./stchaind debug pubkey hN3zeGx6LkZcq9lKL+YlakpZLPfGHLPJo2SgrQgDFcs=                                            
   Address: 8768780A615692B07081314B502B3C18340244EB
   Hex: 84DDF3786C7A2E465CABD94A2FE6256A4A592CF7C61CB3C9A364A0AD080315CB
   JSON (base64): {"type":"tendermint/PubKeyEd25519","value":"hN3zeGx6LkZcq9lKL+YlakpZLPfGHLPJo2SgrQgDFcs="}
   Bech32 Acc: stpub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9smpzk9w
   Bech32 Validator Operator: stvaloperpub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9s68uwts
   Bech32 Validator Consensus: stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc
```

</details>

<br>

#### [`addr`](#addr)

Convert an address between hex encoding and bech32.

```shell
Usage:
  stchaind debug addr <address> [flags]

Flags:
  -h, --help   help for addr
```

<details>
  <summary><code>addr</code>Example</summary>

Command:
```shell
stchaind debug addr st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind debug addr st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
   Address: [78 219 114 177 42 210 128 108 211 55 216 75 38 34 192 23 114 76 212 27]
   Address (hex): 4EDB72B12AD2806CD337D84B2622C017724CD41B
   Bech32 Acc: st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda
   Bech32 Val: stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k
```

</details>

<br>

#### [`raw-bytes`](#raw-bytes)

Convert raw-bytes to hex.

```shell
Usage:
  stchaind debug raw-bytes <raw-bytes> [flags]

Flags:
  -h, --help   help for raw-bytes
```

<details>
  <summary><code>raw-bytes</code>Example</summary>

Command:
```shell
stchaind debug raw-bytes [78 219 114 177 42 210 128 108 211 55 216 75 38 34 192 23 114 76 212 27]
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind debug raw-bytes '[78 219 114 177 42 210 128 108 211 55 216 75 38 34 192 23 114 76 212 27]'
   4EDB72B12AD2806CD337D84B2622C017724CD41B
```

</details>

<br>

***

### `export` Command
Export state to JSON.

```shell
Usage:
  stchaind export [flags]

Flags:
      --for-zero-height          Export state to start at height zero (perform preproccessing)
      --height int               Export state from a particular height (-1 means latest height) (default -1)
  -h, --help                     help for export
      --jail-whitelist strings   List of validators to not jail state export
```

<details>
  <summary><b>Example</b></summary>

Command:
```shell
stchaind export > dump.json --home=node0/stchaind
```

</details>

<br>

***


### `version` Command
Print the app version.

```shell
Usage:
  stchaind version [flags]

Flags:
  -h, --help   help for version
      --long   Print long version information
```

<details>
  <summary><b>Example</b></summary>

Command:
```shell
stchaind version
```

Output:
````shell
root@4b002c3b1bbd:/stchaind# ./stchaind version
  v0.3.0
````

</details>

<br>

***


### `tendermint` Command
Tendermint subcommands

```shell
Usage:
  stchaind tendermint [command]

Available Commands:
  show-node-id   Show this node's ID
  show-validator Show this node's tendermint validator info
  show-address   Shows this node's tendermint validator consensus address
  version        Print tendermint libraries' version
```

#### [`show-node-id`](#show-node-id)

Show this node's ID.

```shell
Usage:
  stchaind tendermint show-node-id [flags]

Flags:
  -h, --help   help for show-node-id
```

<details>
  <summary><code>show-node-id</code>Example</summary>

Command:
```shell
stchaind tendermint show-node-id --home=node0/stchaincli
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind tendermint show-node-id --home=node0/stchaincli
   0131cec55ef9fe874c55a533a3f857deedc68a7
```

</details>

<br>

#### [`show-validator`](#show-validator)

Show this node's tendermint validator info.

```shell
Usage:
  stchaind tendermint show-validator [flags]

Flags:
  -h, --help            help for show-validator
  -o, --output string   Output format (text|json) (default "text")
```

<details>
  <summary><code>show-validator</code>Example</summary>

Command:
```shell
stchaind tendermint show-validator --home=node0/stchaincli 
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind tendermint show-validator --home=node0/stchaincli 
  stvalconspub1zcjduepqsvuwa80g8f9av4jgpj5clcvhdgw0hcsa509zncsysdt82378vkcsldmf0x

```

</details>

<br>

#### [`show-address`](#show-address)

Shows this node's tendermint validator consensus address.

```shell
Usage:
  stchaind tendermint show-address [flags]

Flags:
  -h, --help            help for show-address
  -o, --output string   Output format (text|json) (default "text")
```

<details>
  <summary><code>show-address</code>Example</summary>

Command:
```shell
stchaind tendermint show-address --home=node0/stchaincli
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind tendermint show-address --home=node0/stchaincli 
  stvalcons1xsvax7andy923jpm4f8rl2mfs34kumr8s92sx9
```

</details>

<br>


#### -[`version`](#-version)

Print protocols' and libraries' version numbers against which this app has been compiled.

```shell
Usage:
  stchaind tendermint version [flags]

Flags:
  -h, --help   help for version
```

<details>
  <summary><code>version</code>Example</summary>

Command:
```shell
stchaind tendermint version
```

Output:
```shell
root@4b002c3b1bbd:/stchaind# ./stchaind tendermint version
   tendermint: 0.33.9
   abci: 0.16.2
   blockprotocol: 10
   p2pprotocol: 7
```

</details>

<br>

***
