
Stratos Chain is based on [Tendermint](https://github.com/tendermint/tendermint/tree/master/docs/introduction), which relies on a set of validators to secure the network. This document explains how to become a validator step by step.

In testing phase, the mechanisms and values are subject to change.

# About Validator
> The role of validators is to run a full-node and participate in consensus by broadcasting votes which contain cryptographic signatures signed by their private key. Validators commit new blocks in the blockchain and receive revenue in exchange for their work. They must also participate in governance by voting on proposals. Validators are weighted according to their total stake.

A full-node is a program that fully validates transactions and blocks of a blockchain. In practice, running a full node implies running a non-compromised and up-to-date version of the software with low network latency and with no downtime.

The weight(i.e. voting power) of a validator is determined by the total amount of staking tokens(STOS) bonded as collateral.
These bonded staking tokens can be self-delegated directly by the validator or delegated to the validator by any tokens holders(`delegators`).
Not all the validator candidates will actively participate in block processing. Currently, only the most staked 100 validators, sorted by their weight(voting power), will be in the `active` list and thus gain block rewards.

If the active validators double sign, are frequently offline or do not participate in governance, their staked tokens will be slashed as penalty, which depends on the severity of the violation.

# Becoming a validator
In order to become a validator, First you have installed and run a Stratos-chain full-node. You can [setup your full-node](https://github.com/stratosnet/sds/wiki/Tropos-Incentive-Testnet#Topics) if you haven't yet.

The following instructions assume you have successfully run a Stratos-chain full-node and followed our instructions by default.

## 1. Get Connected to Stratos-chain Testnet
please refer to [Tropos Incentive Testnet](https://github.com/stratosnet/sds/wiki/Tropos-Incentive-Testnet) to
- [x] download related files
- [x] start your Stratos-chain full-node and catch up to the latest block height(synchronization)
- [x] create your Stratos-chain Wallet
- [x] `Faucet` or `send` an amount of tokens to this wallet

## 2. Directory Structure
After the node has finished sync, your Stratos-chain wallet has been created and charged with an amount of tokens,
`$HOME` directory will have a `.stchaind` directory.

```shell
.
├── config
│   ├── addrbook.json
│   ├── app.toml
│   ├── client.toml
│   ├── config.toml
│   ├── genesis.json
│   ├── genesis.json.bak
│   ├── genesis.json.work
│   ├── node_key.json
│   └── priv_validator_key.json
├── data
│   ├── application.db
│   ├── blockstore.db
│   ├── priv_validator_state.json
│   ├── snapshots
│   ├── state.db
│   └── tx_index.db
└── keyring-test
    ├── 6894f6eef2b730a5f071eed1f3aeb471dfeeeaaf.address
    ├── d6052b289b78468612a8f97cf59eac184ba852dd.address
    ├── d704353fe67f948c99d2e3105adc5159c9e8f2af.address
    ├── f07ab66406c02aa1a398f4fa41a91192fae08997.address
    ├── fdb03146cb5a83e08785e8d1f083132d4386b4bd.address
    ├── user0.info
    ├── user10.info
    ├── user1.info
    ├── user2.info
    └── user3.info
```
> By default, the `.stchaind` have been saved or created under the `$HOME` folder. If you are not sure what is your `$HOME` folder, in terminal, use `echo $HOME` to check. In the following instruction, we suppose you have entered the `$HOME` folder(use `cd $HOME`)

> In `config` folder:
> * `addrbook.json` stores peer addresses.
> * `app.toml` contains the default settings required for app.
> * `config.toml` contains various options pertaining to the stratos-chain configurations.
> * `genesis.json` defines the initial state upon genesis of stratos-chain.
> * `node_key.json` contains the node private key and should thus be kept secret.
> * `priv_validator_key.json` contains the validator address, public key and private key, and should thus be kept secret.

> In `data` folder:
> * All `*.db` folders are `Tendermint` databases
> * `Tendermint` uses a `write ahead log` (WAL) for consensus
> * `priv_validator_state.json`holds the validator's state

In Linux:
```shell
echo $HOME
/home/<your login name>
```

In Mac:
```shell
echo $HOME
/Users/<your login name>
```


## 3. Check your wallet account balance and account type
```shell
./stchaind query bank balances st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
balances:
- amount: "990000000000000"
  denom: ustos
- amount: "990000000000000"
  denom: utros
pagination:
  next_key: null
  total: "0"

```


```shell
./stchaind query account st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
|
'@type': /stratos.types.v1.EthAccount
base_account:
  account_number: "1"
  address: st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0
  pub_key: null
  sequence: "0"
code_hash: 0xc5d2460186f7233c927e7db2dcc703c0e500b653ca82273b7bfad8045d85a470

```

## 4. Get a new validator's pubkey
Validators are actors on the network committing new blocks by submitting their votes.
It refers to the node itself, not a single person or a single account. In Stratos-chain,
The protocol requires a fixed known set of validators, where each validator is identified by their public key.
To get the node public key, run the following command under your node folder.

```shell
# Make sure we are inside the home directory
cd $HOME
./stchaind tendermint show-validator --home=./node/stchaind

# expected output
{"@type":"/cosmos.crypto.ed25519.PubKey","key":"JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg="}
```

## 5. Create a new validator
A validator can be crested by sending a `create-validator` transaction command

> DON'T USE MORE STAKING TOKEN THAN YOU HAVE

Where:
> * pubKey: The private key associated with this Tendermint PubKey is used to sign prevotes and precommits. Got form step4
> * moniker: the validator's name, which is going to be the public name associated to your validator that can easily identify you among all the other validators.
> * website: website(Optional)
> * description: description(Optional)
> * commission-rate: The commission rate on block rewards and fees charged to delegators
> * commission-max-rate: The maximum commission rate which this validator can charge. The `commission-max-change-rate` is used to measure % point change over the commission-rate, e.g., 1% to 2% is a 100% rate increase. This flags cannot be changed after create-validator is processed
> * commission-max-change-rate: The maximum daily increase of the validator commission. This flags cannot be changed after create-validator is processed
> * min-self-delegation: Minimum amount of tokens the validator needs to have bonded at all time. It is a strictly positive integer that represents the minimum amount of self-delegated staking token your validator must always have. A validator with a self delegation lower than this number will automatically be unbonded.
> * The minimum amount of tokens that must be delegated to be a bonded validator is "1" = 1000000ustos.

Example:
```shell
$ ./stchaind tx staking create-validator \
./stchaind tx staking create-validator \
--amount=100000000000ustos \
--pubkey='{"@type":"/cosmos.crypto.ed25519.PubKey","key":"JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg="}' \
--moniker="myValidator" \
--chain-id=testchain_1-1  --keyring-backend=test --home=./node/stchaind --gas=auto -y \
--commission-rate=0.10 \
--commission-max-rate=0.20 \
--commission-max-change-rate=0.01 \
--min-self-delegation=1 \
--from=st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0 \
--gas=auto -y
```

## 6. Different Validator States
After a validator is created with a `create-validator` transaction, the validator is in one of three states:

> * In validator set: Validator is in the active set and participates in consensus. Validator can be slashed for misbehavior.
>
> * Jailed: Validator misbehaved and is in jail.
>
> * Unbonded: Validator is not in the active set. Validator cannot be slashed. It is still possible to delegate tokens to an unbonded validator. Undelegating from an unbonded validator is immediate.

In the response of `query staking validators` command in Step7, the value of `jailed` implies if a validator is in jail, while the value of status implies its bonding `status`:

```shell
  // UNSPECIFIED defines an invalid validator status.
  BOND_STATUS_UNSPECIFIED = 0 
  // UNBONDED defines a validator that is not bonded.
  BOND_STATUS_UNBONDED = 1 
  // UNBONDING defines a validator that is unbonding.
  BOND_STATUS_UNBONDING = 2 
  // BONDED defines a validator that is bonded.
  BOND_STATUS_BONDED = 3 
```

## 7. View validator/validators
### View all validators
```shell
$ ./stchaind query staking validators
- |
  validators:
- commission:
    commission_rates:
      max_change_rate: "0.010000000000000000"
      max_rate: "0.200000000000000000"
      rate: "0.100000000000000000"
    update_time: "2022-05-26T20:09:19.421726829Z"
  consensus_pubkey:
    '@type': /cosmos.crypto.ed25519.PubKey
    key: JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg=
  delegator_shares: "500000000000.000000000000000000"
  description:
    details: ""
    identity: ""
    moniker: node
    security_contact: ""
    website: ""
  jailed: false
  min_self_delegation: "1"
  operator_address: stvaloper16uzr20lx072gexwjuvg94hz3t8y73u40sce9v9
  status: BOND_STATUS_BONDED
  tokens: "500000000000"
  unbonding_height: "0"
  unbonding_time: "1970-01-01T00:00:00Z"

```

### View a specific validator

```shell
./stchaind query staking validator <your_validator_operator_address>
```

```shell
./stchaind query staking validator stvaloper16uzr20lx072gexwjuvg94hz3t8y73u40sce9v9
|
commission:
  commission_rates:
    max_change_rate: "0.010000000000000000"
    max_rate: "0.200000000000000000"
    rate: "0.100000000000000000"
  update_time: "2022-05-26T20:09:19.421726829Z"
consensus_pubkey:
  '@type': /cosmos.crypto.ed25519.PubKey
  key: JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg=
delegator_shares: "500000000000.000000000000000000"
description:
  details: ""
  identity: ""
  moniker: node
  security_contact: ""
  website: ""
jailed: false
min_self_delegation: "1"
operator_address: stvaloper16uzr20lx072gexwjuvg94hz3t8y73u40sce9v9
status: BOND_STATUS_BONDED
tokens: "500000000000"
unbonding_height: "0"
unbonding_time: "1970-01-01T00:00:00Z"

```
> As an active validator, the value of status should be `BOND_STATUS_BONDED` and `jailed` is false.

> From all validator candidates, only the top 100 validators with the most total stake are the active validators. If a validator's total stake falls below the top 100, then that validator loses their validator privileges. The validator cannot participate in consensus until the stake is high enough to be in the top 100. In [`Stratos Exporer`](https://explorer-tropos.thestratos.org/), the validator is shown in `inactive` list, but not `active` list.


## 8. Validator Operations
We listed some examples of commonly used commands for validators
> You may need to replace the values in these examples with your own data
> The current `chain-id` can be found on the [`Stratos Explorer`](https://explorer-tropos.thestratos.org/) right next to the search bar at the top of the page.
> In the testing phase, `--keyring-backend=test`

* [`staking` module](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(Part1)#staking-module)

  responsible for the proof of stake (PoS) layer of the Stratos-chain. It contains create/edit validator as well as delegation operations.

    * Create new validator initialized with a self-delegation to it.

  Example:
  ```shell
  ./stchaind tx staking create-validator \
  ./stchaind tx staking create-validator \
  --amount=100000000000ustos \
  --pubkey='{"@type":"/cosmos.crypto.ed25519.PubKey","key":"JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg="}' \
  --moniker="myValidator" \
  --chain-id=testchain_1-1  --keyring-backend=test --home=./node/stchaind --gas=auto -y \
  --commission-rate=0.10 \
  --commission-max-rate=0.20 \
  --commission-max-change-rate=0.01 \
  --min-self-delegation=1 \
  --from=st1dz20dmhjkuc2tur3amgl8t45w807a640leh8p0 \
  --gas=auto -y
  ```

    * Edit(modify) an existing validator Info(params). You can add more information to the validator, such as `--website`, or `--memo`.

  Example:
  ```shell
  ./stchaind tx staking edit-validator \
  --chain-id=test-chain \
  --keyring-backend=test \
  --min-self-delegation=100 \
  --from=st1gamc7ajhzukp08nle9z9asyfx4u4dlz5xpfu7e \
  --memo="Change min-self-delegation to 100" \
  --gas=auto
  ```
    * Delegate an amount of liquid coins to a validator from your wallet.

  Example:
  ```shell
  ./stchaind tx staking delegate stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k 1000ustos \
  --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda \
  --chain-id=test-chain \
  --keyring-backend=test \
  --gas=auto
  ```

    * Unbond an amount of bonded shares from a validator.

  Example:
  ```shell
  ./stchaind tx staking unbond stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u 10000ustos \
  --from=st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh \
  --keyring-backend=test \
  --chain-id=test-chain \
  --gas=auto
  ```

    * Query delegations for an individual delegator on all validators.

  Example:
  ```shell
  ./stchaind query staking delegations st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain
  ```

    * Query details about an individual validator.

  Example:
  ```shell
  ./stchaind query staking validator stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain
  ```

    * Query values for amounts stored in the staking pool.

  Example:
  ```shell
  ./stchaind query staking validators --chain-id=test-chain
  ``` 

* [`distribution` module](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(Part1)#distribution-module)

  responsible for distributing staking rewards between validators, delegators, and the Community Pool. It contains operations to claim rewards form a validator and specially, query all slashes of a validator. You cannot withdraw a part of reward. Every time you withdraw, all reward will be withdrawn.

    * Withdraw rewards from a given delegation address and optionally withdraw validator's commission if the delegation address given is a validator operator.

  Example:
  ```shell
  ./stchaind tx distribution withdraw-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k \
  --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda \
  --chain-id=test-chain \
  --keyring-backend=test \
  --gas=auto
  ```

    * Withdraw all delegation rewards for a delegator.

  Example:
  ```shell
  ./stchaind tx distribution withdraw-all-rewards \
  --from=st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda \
  --chain-id=test-chain \
  --keyring-backend=test \
  --gas=auto
  ```

    * Query all rewards earned by a delegator, optionally restrict to reward from a single validator.

  Example:
  ```shell
  ./stchaind query distribution rewards st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain --height=9765
  ```

    * Query distribution outstanding (un-withdrawn) rewards for a validator and all their delegations.

  Example:
  ```shell
  ./stchaind query distribution validator-outstanding-rewards stvaloper1fmdh9vf262qxe5ehmp9jvgkqzaeye4qmxjrr3k --chain-id=test-chain --height=9765
  ```

    * Query all coins in the `community pool`.

  Example:
  ```shell
  ./stchaind query distribution community-pool --chain-id=test-chain --height=9765
  ```

    * Query all slashes of a validator for a given block range.

  Example:
  ```shell
  ./stchaind query distribution slashes stvaloper1095s2f3m60qz48spy3wr52gw8xmy7xqywnxnrq 0 5000 --chain-id=test-chain
  ``` 

* [`slashing` module](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(Part1)#slashing-module)

  responsible for enabling Stratos Chain to penalize any validator for an attributable violation of protocol rules by slashing (i.e. partially destroying) the bonded tokens. We usually use `unjail` command to un-jail a validator and Information about validator's liveness activity is tracked through `signing-info`.

    * Unjail a jailed validator.

  Example:
  ```shell
  ./stchaind tx slashing unjail --from st1fmdh9vf262qxe5ehmp9jvgkqzaeye4qm372rda --chain-id=test-chain --keyring-backend=test --gas=auto
  ``` 

    * Use a validators' consensus public key to find the signing-info for that validator.

  Example:
  ```shell
  ./stchaind query slashing signing-info stvalconspub1zcjduepqsnwlx7rv0ghyvh9tm99zle39df99jt8hccwt8jdrvjs26zqrzh9shdmgyc  --chain-id=test-chain
  ``` 

You can find all detailed explanations at
* [Stratos-chain 'stchaind' Commands(Part1)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60./stchaind%60-Commands(Part1))
* [Stratos-chain 'stchaind' Commands(Part2)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(Part2))
* [Stratos-chain 'stchaind' Commands](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands)
* [Stratos-chain REST APIs](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-REST-APIs)

## 9. Slashing

`slashing` is a validator punishment mechanism. If a validator misbehaves, its bonded stake along with its delegators' stake will be slashed. As [Cosmos](https://github.com/cosmos/cosmos/blob/master/VALIDATORS_FAQ.md) states, _there are 3 main faults that can result in slashing of funds for a validator and its delegators_:

* Double-sign: occurs when a validating entity (private key) submits two signed messages for the same block. `double-sign` makes it more difficult for the network to reach consensus.
  The system will then permanently burn ("slash") that validator's total delegations (stake-backing) by the parameter `SlashFractionDoubleSign`(5% currently).
  All delegators to an offending validator will lose 5% of all STOSs delegated to this validator. At this point the validator will be [`tombstoned`](https://docs.cosmos.network/v0.42/modules/slashing/07_tombstone.html),
  which means the validator will be permanently removed from the active validator set, and can never unjail.

* Unavailability(Downtime): It occurs when a validator is unavailable to sign transactions on a blockchain for a certain period of time.
  for example, if a validator in the active set is offline for too long(missing more than 95% of the last 10.000 blocks),
  the validator will be slashed by the parameter `SlashFractionDowntime`(0.01%)
  and temporarily removed from the active set(`jailed`) for at least the `DowntimeJailDuration`(10 minutes currently).
  If the jailing is due to being offline for too long, the validator can send an `unjail` transaction in order to re-join the validator set.

* Non-voting: If a validator did not vote on a proposal and once the fault is reported, its stake will receive a minor slash.

We have to be aware that even if a validator does not intentionally misbehave, it can still be slashed if
* its node crashes
* looses connectivity
* gets [DDOSed](https://www.kaspersky.com/resource-center/threats/ddos-attacks)
* its private key is compromised

## 10. Validators FAQ

### Why the validator status is `0` and cannot find it in `active` list?

Validator status is 0 means that the validator stake is `unbonded`. When using create-validator transaction,
you have defined the flag min-self-delegation, the minimum amount of stake the validator needs to have bonded at all time.
If the validator's self-delegated stake falls below this limit, their entire staking pool will unbond and the validator status is 0.
Although this validator has been created, it will not show in the validator set.

You need to delegate more tokens to this validator until the amount of stake is more than `min-self-delegation`.

> Note, min-self-delegation=1 means the minimum amount of stake is 1000000ustos.

In addition, since we limited the number of active validators to the most staked 100 candidates, if your validator's total stake less than that of the 100th validator, your validator will lose its validator privileges and will not display in the `active` validator set.
The minimum stake of an `active` validator(stake of the 100th validator) can can be found at [`Stratos Exporer`](https://explorer-tropos.thestratos.org/).

To solve this problem, you can get more tokens delegated until the total stake of your validator is more than the minimum stake of an `active` validator using the following command
```shell
./stchaind tx staking delegate <validator-addr> <amount> \
--from=<name|address of private key> \
--chain-id=<current chain-id> \
--keyring-backend=<keyring's backend'> \
--gas=auto
```

### Why my validator is `jailed` and inactive?

Sometimes, you may see your validator is jailed and the voting power become 0.
The shares of the validator are `unbonded` in order to not affecting the running of the network.
If this happens, check your validator information and see if your validator was jailed by sending the following command.

  ```shell
  $ ./stchaind query staking validator <validator_operator_address>
  ...
  jailed: true
  status: 1
  ...
  
  ```
This means the validator is `jailed` and the validator status is `unbonding`.

>  A lot of scenarios may lead to a validator jailing, like:
> * Double-sign. Validator cannot re-join to validator set.
> * Unbond too many stake, making the bonded stake is lower than the `min-self-delegation`
> * Downtime: unavailable to sign transactions on a blockchain for a certain period of time
> * Non-voting
> * Low on disk space
> * Node crashes(node does not start or does not catch up to the latest block)

Except for `double-sign`, you have to wait for your node finishes catch-up and wait at least 10 minutes(downtime jail duration).

Then, you can [unjail your validator](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands(Part1)#-unjail).

Finally, check your validator again to see if the validator's voting-power is back.

If the problem still persists, please make sure you have enough tokens delegated to your validator.

### How can I check my validator info such as voting-power?

There are three ways to check it:
* [Stratos Explorer](https://explorer-tropos.thestratos.org/validators)

* `status` Command
  ```shell
  $ ./stchaind status
  ```
  Response
  ```json   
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
        "latest_block_hash": "29D5FD3DDE1885519C40BACC2C23D98B0860A57CDDB40B8F5BCCAC3A10C44C92",
        "latest_app_hash": "F794A685008D922E311FD160E3C84EA6B9B761CECE8E1A9650F02DB5BDC678F0",
        "latest_block_height": "1044",
        "latest_block_time": "2022-06-28T21:54:25.9805976Z",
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
    }
  ```
* API
    ```shell
    curl localhost:26657/status
    ```
  Response

  ```json
    {
  "jsonrpc": "2.0",
  "id": -1,
  "result": {
    "node_info": {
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
    "sync_info": {
      "latest_block_hash": "6243D20E9D388D6C5903A29FCEA47FCAD1B9B49CFB1078EA67DD22C894520888",
      "latest_app_hash": "F73F50A544BD57FD7274A335E02F81482A66E424E0D599AE57E0C44FDE1DA1E0",
      "latest_block_height": "1058",
      "latest_block_time": "2022-06-28T21:55:36.308897848Z",
      "earliest_block_hash": "AC57C9FB621B8F2C5BE1869FC8C1793CF247A2B6833734F0120F87262B899706",
      "earliest_app_hash": "E3B0C44298FC1C149AFBF4C8996FB92427AE41E4649B934CA495991B7852B855",
      "earliest_block_height": "1",
      "earliest_block_time": "2022-05-26T20:09:19.421726829Z",
      "catching_up": false
    },
    "validator_info": {
      "address": "9C9810AF31EA8D8A413120423405147D5BC7DF1E",
      "pub_key": {
        "type": "tendermint/PubKeyEd25519",
        "value": "JwtmYzaX0b+zjuDypUI2+qy8wa/LFtUUUg0+vr11tpg="
      },
      "voting_power": "500000"
    }
  }
  ```

### Is there any minimum amount of stake to delegate to a validator? and is there a minimum amount of STOS that must be delegated to be an active (bonded) validator?

There's no limitation for delegating the validator, but a tiny amount of delegation may be ignored by the algorithm when distributing rewards.

When you use `create-validator` transaction to create a validator, the flag `--min-self-delegation` defines the minimum amount of stake. If a validator's bonded stake goes below the limit that it predefined, this validator and all of its delegators will unbond. In testing phase, the system takes only the top 100 validators with the highest weight(voting power) into the `active` list. The more bonded stake a validator has, the more possible to be an `active` one. We recommend 100,000,000,000ustos (100STOS) when you create your validator.

     `--min-self-delegation=1` means `1000,000ustos`

### What is self-delegation? How can I increase my self-delegation?
`Self-delegation` is a delegation of stake from a validator to itself. The delegated amount can be increased by sending a `delegate` transaction from your validator's wallet address.

### What are the responsibilities of a validator?
Validators have two main responsibilities:

* Be able to constantly run a correct version of the software: Validators need to make sure that their servers are always online and their private keys are not compromised.
* Actively participate in governance: Validators are required to vote on every proposal.

Additionally, they should always be up-to-date with the current state of the ecosystem so that they can easily adapt to any change.

### How often will a validator be chosen to propose the next block?
The validator that is selected to propose the next block is called proposer. Each proposer is selected deterministically,
and the frequency of being chosen is proportional to the voting power (i.e. amount of bonded tokens) of the validator.

### Why validator keeps getting jailed after some time?
If you have tried to `unjail`, but your node is jailed again shortly after, it most probably means that your validator has been tombstoned.

A validator is in `tombstone` status only when it double-signs. Once your validator double-signs it will no longer be able to re-join the active set with the same validator key.

In order to avoid this, you need to always make sure that each of your nodes does not validate with the same private key.

Also, once your validator is tombstoned, all you can do is create a new one, and earn again all the delegations that you had before.