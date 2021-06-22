# Overview

Modules active in the Stratos-chain Hub with parameters that may be altered via governance proposal

* [`auth`](#auth): Authentication of accounts and transactions
* [`bank`](#bank): Token transfer functionalities
* [`gov`](#gov): On-chain governance proposals and voting
* [`staking`](#staking): Proof-of-stake layer
* [`slashing`](#slashing): Validator punishment mechanisms
* [`distribution`](#distribution): Fee distribution and staking token provision distribution
* [`crisis`](#crisis): Halting the blockchain under certain circumstances
* [`mint`](#mint):  Creation of new units of staking token

Prior to sending the transaction that submits the proposal on-chain, a JSON file(eg. paramchanges.json) must be created. This file will contain the information that will be stored on-chain as the governance proposal. For each parameter-change proposal, there are six components

* [`title`](#title): the distinguishing name of the proposal, typically the way the that explorers list proposals
* [`description`](#description): the body of the proposal that further describes what is being proposed and details surrounding the proposal
* [`subspace`](#subspace): the Stratos-chain Hub module with the parameter that is being changed
* [`key`](#key): the parameter that will be changed
* [`value `](#value ): the value of the parameter that will be changed by the governance mechanism
* [`deposit`](#deposit): the value of the parameter is an array(Coins). A simple `deposit` looks like
```
  "deposit": [
    {
      "denom": "ustos",
      "amount": "10000"
    }
  ]
```
 > [`denom`](#denom): ustos(micro-STOS) will be the type of asset used as the deposit

> [`amount`](#amount): the amount that will be contributed to the deposit (in micro-STOSs "ustos") from the account submitting the proposal

Then, use the following command to submit this parameter-change proposal

```
stratos-chaincli tx gov submit-proposal param-change patn/to/paramchanges.json --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
```
Next, we can get the current `chain state` by dumping a the JSON file using the following command(or other specific commands, which will be discussed in each module), where we can find all the details of these parameters to verify the parameter-change proposals.

```
stratos-chaind export > dump.json --home=node0/stratos-chaind/
```

Finally, this article refers to [`Cosmos Parameter-Change Documentation`](https://figment.io/resources/cosmos-parameter-change-documentation/), where more details and explanations could be found. 

# Stratos-chain Hub - Index of Parameters

<a name="auth"/>

## The `auth` Module
The `auth` module is responsible for authenticating accounts and transactions. `auth` currently has five parameters that may be modified by governance proposal
1. [`MaxMemoCharacters`](#1-maxmemocharacters) - 512
2. [`TxSigLimit`](#2-txsiglimit) - 7
3. [`TxSizeCostPerByte`](#3-txsizecostperbyte) - 10
4. [`SigVerifyCostED25519`](#4-sigverifycosted25519) - 590
5. [`SigVerifyCostSecp256k1`](#5-sigverifycostsecp256k1) - 1000

### 1. `MaxMemoCharacters`
The character limit for each transaction memo.  `Stratos-chain` default: `512`

This parameter limits the number of characters that may be included in the memo line of each transaction.

### 2. `TxSigLimit`
The max number of signatures per transaction. `Stratos-chain` default: `7`

Users and applications may create multisignature (aka multisig) accounts. These accounts require more than one signature to generate a transaction. This parameter limits the number of signatures in a transaction.

### 3. `TxSizeCostPerByte`
Sets the cost of transactions, in units of gas. It is used to compute the gas-unit consumption for each transaction.`Stratos-chain` default: `10`

### 4. `SigVerifyCostED25519`
The cost for verifying ED25519 signatures, in units of gas. `Stratos-chain` default: `590`

`SigVerifyCostED25519` is the gas (i.e. computational) cost for verifying ED25519 signatures, and ED25519-based transactions are not currently accepted by the Stratos-chain Hub.

#### Notes
Ed25519 signatures will be verified and can be considered valid, so the gas to verify them will be consumed. However, the transaction itself will be rejected.

### 5. `SigVerifyCostSecp256k1`
The cost for verifying Secp256k1 signatures, in units of gas. `Stratos-chain` default: `1000`

Secp256k1 is an elliptic curve domain parameter for cryptographic signatures used by user accounts in the Stratos-chain Hub. `SigVerifyCostSecp256k1` is the gas cost for verifying Secp256k1 signatures. Practically all Stratos-chain Hub transactions require Secp256k1 signature verifications.

#### Notes
There should be a better understanding of what the potential implications are for changing `SigVerifyCostSecp256k1`. For example, gas calculations are important because blocks have a gas limit. Transactions could be rejected for exceeding the block gas limit, breaking application functionality or perhaps preventing addresses controlled by multiple signatures from moving funds.

### Technical Specifications

The `auth` module is responsible for specifying the base transaction and account types for an application, since the SDK itself is agnostic to these particulars. It contains the ante handler, where all basic transaction validity checks (signatures, nonce, auxiliary fields) are performed, and exposes the account keeper, which allows other modules to read, write, and modify accounts.

The `auth` module contains the following parameters

| Key                    | Type            | Stratos-chain genesis setting|
|------------------------|-----------------|---------|
| MaxMemoCharacters      | string (uint64) | "512"   |
| TxSigLimit             | string (uint64) | "7"     |
| TxSizeCostPerByte      | string (uint64) | "10"    |
| SigVerifyCostED25519   | string (uint64) | "590"   |
| SigVerifyCostSecp256k1 | string (uint64) | "1000"  |


### Example: changing all parameters from the `auth` module
```
{
  "title": "Param-Change All auth Params",
  "description": "This is a test to update all param-changes together in auth Module",
  "changes": [
    {
      "subspace": "auth",
      "key": "MaxMemoCharacters",
      "value": "512"
    },

    {
      "subspace": "auth",
      "key": "TxSigLimit",
      "value": "7"
    },

    {
      "subspace": "auth",
      "key": "TxSizeCostPerByte",
      "value": "10"
    },

    {
      "subspace": "auth",
      "key": "SigVerifyCostED25519",
      "value": "590"
    },

    {
      "subspace": "auth",
      "key": "SigVerifyCostSecp256k1",
      "value": 	"1000"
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
***
<a name="bank"/>

## The `bank` Module
The `bank` module is responsible for token transfer functionalities. `bank` currently has one parameter that may be modified by governance proposal
1. [`sendenabled`](#1-sendenabled) - true

### 1. `sendenabled`
Token transfer functionality. `Stratos-chain` default: `true`

Transfer functionality may be disabled and enabled via governance proposal. Setting the `sendenabled` parameter to `true` will enable STOSs to be transferred between accounts.

### Technical Specifications

The `bank` module is responsible for handling multi-asset coin transfers between accounts and tracking special-case pseudo-transfers, which must work differently with particular kinds of accounts (notably delegating/undelegating for vesting accounts). It exposes several interfaces with varying capabilities for secure interaction with other modules, which must alter user balances.

The `bank` module contains the following parameter

| Key                    | Type            | Stratos-chain genesis setting|
|------------------------|-----------------|---------|
| sendenabled            | bool            | true    |

### Example: changing all parameters from the `bank` module
```
{
  "title": "Param-Change All bank Params",
  "description": "This is a test to update all param-changes together in bank Module",
  "changes": [
    {
      "subspace": "bank",
      "key": "sendenabled",
      "value": true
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
***
<a name="gov"/>

## The `gov` Module
The `gov` module is responsible for on-chain governance proposals and voting functionality. `gov` currently has three parameters with six subkeys that may be modified by governance proposal
1. [`depositparams`](#1-depositparams)
   - [`min_deposit`](#min_deposit) - `512000000` `ustos` (micro-STOSs)
   - [`max_deposit_period`](#max_deposit_period) - `1209600000000000` (nanoseconds) = 1209600seconds = 14days

2. [`votingparams`](#2-votingparams)
   - [`voting_period`](#voting_period) - `1209600000000000` (nanoseconds) = 1209600seconds = 14days

3. [`tallyparams`](#3-tallyparams)
   - [`quorum`](#quorum) - `0.400000000000000000` (proportion of network)
   - [`threshold`](#threshold) - `0.500000000000000000` (proportion of voting power)
   - [`veto`](#veto) - `0.334000000000000000` (proportion of voting power)

### 1. `depositparams`
#### `min_deposit`
The minimum deposit required for a proposal to enter the [voting period](#voting_period), in `micro-STOSs`. `Stratos-chain` default: `512000000`

Prior to a governance proposal entering the [voting period](#voting_period) (i.e. for the proposal to be voted upon), there must be at least a minimum number of ATOMs deposited. Anyone may contribute to this deposit. Deposits of passed and failed proposals are returned to the contributors. Deposits are burned when proposals 1) [expire](#max_deposi_tperiod), 2) fail to reach [quorum](#quorum), or 3) are [vetoed](#veto). This parameter subkey value represents the minimum deposit required for a proposal to enter the [voting period](#voting_period) in `micro-STOSs`, where `512000000ustos` is equivalent to 512 STOS.

#### `max_deposit_period`
The maximum amount of time that a proposal can accept deposit contributions before expiring, in nanoseconds. `Stratos-chain` default: `1209600000000000`= `14 days`

Prior to a governance proposal entering the [voting period](#voting_period), there must be at least a minimum number of STOSs deposited. This parameter subkey value represents the maximum amount of time that the proposal has to reach the minimum deposit amount before expiring. The maximum amount of time that a proposal can accept deposit contributions before expiring is currently `1209600000000000` nanoseconds or 14 days. If the proposal expires, any deposit amounts will be burned.


### 2. `votingparams`
#### `voting_period`
The maximum amount of time that a proposal can accept votes before the voting period concludes, in nanoseconds. `Stratos-chain` default: `1209600000000000` = `14 days`

Once a governance proposal enters the voting period, there is a maximum period of time that may elapse before the voting period concludes. This parameter subkey value represents the maximum amount of time that the proposal has to accept votes, which is currently `1209600000000000` nanoseconds or 14 days. If the proposal vote does not reach quorum (i.e. 40% of the network's voting power is participating) before this time, any deposit amounts will be burned and the proposal's outcome will not be considered to be valid. Voters may change their vote any number of times before the voting period ends. This voting period is currently the same for any kind of governance proposal.
 
### 3. `tallyparams`
#### `quorum`
The minimum proportion of network voting power required for a governance proposal's outcome to be considered valid. `Stratos-chain` default: `0.400000000000000000`

Quorum is required for the outcome of a governance proposal vote to be considered valid and for deposit contributors to recover their deposit amounts, and this parameter subkey value represents the minimum value for quorum. Voting power, whether backing a vote of 'yes', 'abstain', 'no', or 'no-with-veto', counts toward quorum. If the proposal vote does not reach quorum (i.e. 40% of the network's voting power is participating) before this time, any deposit amounts will be burned and the proposal outcome will not be considered to be valid.


#### `threshold`
The minimum proportion of participating voting power required for a governance proposal to pass. `Stratos-chain` default: `0.500000000000000000`

A simple majority 'yes' vote (ie. 50% of participating voting power) is required for a governance proposal vote to pass. Though necessary, a simple majority 'yes' vote may not be sufficient to pass a proposal in two scenarios
1. Failure to reach [quorum](#quorum) of 40% network power or
2. A 'no-with-veto' vote of 33.4% of participating voting power or greater.

If a governance proposal passes, deposit amounts are returned to contributors. If a text-based proposal passes, nothing is enacted automatically, but there is a social expectation that participants will co-ordinate to enact the commitments signaled in the proposal. If a parameter change proposal passes, the protocol parameter will automatically change immediately after the [voting period](#votingperiod) ends, and without the need to run new software. If a community-spend proposal passes, the Community Pool balance will decrease by the number of ATOMs indicated in the proposal and the recipient's address will increase by this same number of STOSs immediately after the voting period ends.

#### `veto`
The minimum proportion of participating voting power to veto (i.e. fail) a governance proposal. `Stratos-chain` default: `0.334000000000000000`

Though a simple majority 'yes' vote (i.e. 50% of participating voting power) is required for a governance proposal vote to pass, a 'no-with-veto' vote of 33.4% of participating voting power or greater can override this outcome and cause the proposal to fail. This enables a minority group representing greater than 1/3 of voting power to fail a proposal that would otherwise pass.

### Technical Specifications

The `gov` module is responsible for the on-chain governance system. In this system, holders of the native staking token of the chain may vote on proposals on a 1-token per 1-vote basis. Next is a list of features the module currently supports

- **Proposal submission**: Users can submit proposals with a deposit. Once the minimum deposit is reached, proposal enters voting period
- **Vote**: Participants can vote on proposals that reached MinDeposit
- **Inheritance and penalties**: Delegators inherit their validator's vote if they don't vote themselves.
- **Claiming deposit**: Users that deposited on proposals can recover their deposits if the proposal was accepted OR if the proposal never entered voting period.

The `gov` module contains the following parameters

| Key           | Type     | Stratos-chain genesis setting                                                                     |
|---------------|--------  |----------------------------------------------------------------------------------------------------|
| depositparams | object   | {"min_deposit":[{"denom":"ustos","amount":"512000000"}],"max_deposit_period":"1209600000000000"}   (14days)  |
| **Subkeys** |
| min_deposit        | array (coins)      | [{"denom":"ustos","amount":"512000000"}] |
| max_deposit_period | string (time ns)   | "1209600000000000"    (14days)           |

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| votingparams  | object | {"voting_period":"1209600000000000"}  (14days)   |
| **Subkey** |
| voting_period      | string (time ns) | "1209600000000000" (14days) |

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| depositparams | object | {"min_deposit":[{"denom":"ustos","amount":"512000000"}],"max_deposit_period":"1209600000000000"}   (14days)  |
| **Subkeys** |
| quorum             | string (dec)     | "0.400000000000000000" |
| threshold          | string (dec)     | "0.500000000000000000"                       |
| veto               | string (dec)     | "0.334000000000000000" |

__NOTE__: The governance module contains parameters that are objects unlike other
modules. If only a subset of parameters are desired to be changed, only they need
to be included and not the entire parameter object structure.

### Current Parameters
The current parameter values (in case they were modified via governance proposal post-launch) can be queried with command. Here is the query command for all or some of current parameters' values 
```
# Query the parameters of the governance process
stratos-chaincli query gov params --home=node0/stratos-chaincli --chain-id=test-chain-localnet

# Query the parameters (voting|tallying|deposit) of the governance process
stratos-chaincli query gov param voting --home=node0/stratos-chaincli --chain-id=test-chain-localnet
stratos-chaincli query gov param tallying --home=node0/stratos-chaincli --chain-id=test-chain-localnet
stratos-chaincli query gov param deposit --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

### Example: changing all parameters from the `gov` module
```
{
  "title": "Param-Change All GOV Params",
  "description": "This is a test to update all param-changes together in GOV Module",
  "deposit": [
    {
      "denom": "ustos",
      "amount": "10000"
    }
  ],
  "changes": [
    {
      "subspace": "gov",
      "key": "depositparams",
      "value": {
        "max_deposit_period": "100000000000"
      }
    },
    {
      "subspace": "gov",
      "key": "depositparams",
      "value": {
        "min_deposit": [
          {
            "denom": "ustos",
            "amount": "10000"
          }
        ]
      }
    },
    {
      "subspace": "gov",
      "key": "votingparams",
      "value": {
        "voting_period": "100000000000"
      }
    },

    {
      "subspace": "gov",
      "key": "votingparams",
      "value": {
        "voting_period": "100000000000"
      }
    },
    {
      "subspace": "gov",
      "key": "tallyparams",
      "value": {
        "quorum": "0.400000000000000000",
        "threshold": "0.500000000000000000",
        "veto": "0.334000000000000000"
      }
    }

  ]
}
```

### Checking the current parameters of the `gov` module
```
root@9ea7c19ae1d5:/stratos-chaind# ./stratos-chaincli query gov params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
voting_params:
  voting_period: 1m40s
tally_params:
  quorum: "0.400000000000000000"
  threshold: "0.500000000000000000"
  veto: "0.334000000000000000"
deposit_parmas:
  min_deposit:
  - denom: ustos
    amount: "10000"
  max_deposit_period: 1m40s

```

***

<a name="staking"/>

## The `staking` Module
The `staking` module is responsible for the proof of stake (PoS) layer of the Stratos-chain. `staking` currently has four parameters that may be modified by governance proposal
1. [`UnbondingTime`](#1-UnbondingTime) - 1814400000000000 (nanoseconds) = 1814400seconds = 21days
2. [`MaxValidators`](#2-MaxValidators) - 100
3. [`KeyMaxEntries`](#3-KeyMaxEntries) - 7
4. [`BondDenom`](#4-BondDenom) - ustos(micro-STOS)
5. [`HistoricalEntries`](#5-HistoricalEntries) - 0

### 1. `UnbondingTime`
The time duration required for bonded STOSs to unbond and become transferrable, in nanoseconds.  `Stratos-chain` default: `1814400000000000`, 21days.

In order to participate as a Stratos-chain Hub validator or delegator, STOSs must be bonded (also known as staking). Once bonded, STOSs are locked by the protocol and are no longer transferrable. When STOS unbonding is initiated, the `UnbondingTime` of 1814400000000000 nanoseconds (21 days) duration must pass before the STOSs will be unlocked and transferrable.

#### Notes
The ability to punish a validator for committing equivocation is associated with the strength of the protocol's security guarantees.

### 2. `MaxValidators`
The maximum number of validators that may participate in validating blocks, earning rewards, and governance voting. `Stratos-chain` default: `100`

Validators are ranked by stake-backing based upon the sum of their delegations, and only the top 100 are designated to be active (aka "the active set"). The active set may change any time delegation amounts change. Only active validators may participate in validating blocks, earning rewards, and governance voting. STOS-holders may participate in staking by delegating their bonded STOSs to one or more validators in the active set. Delegators may only earn rewards and have their governance votes count if they are delegating to an active validator, the set of which is capped by `MaxValidators`.

### 3. `KeyMaxEntries`
The maximum number of unbondings between a delegator and validator within the [unbonding period](#1-UnbondingTime).

A delegator's maximum number of simultaneous redelegations from one validator to another validator within the [unbonding period](#1-UnbondingTime). `Stratos-chain` default: `7`

Each delegator has a limited number of times that they may unbond STOS amounts from a unique validator within the [unbonding period](#1-UnbondingTime). Each delegator also has a limited number of times that they may redelegate from one unique validator to another unique validator within the unbonding period. This limit is set by the parameter `KeyMaxEntries`, which is currently `7`.

### 4. `BondDenom`
The unit and denomination for the asset bonded in the system. `Stratos-chain` default: `ustos`

When using an asset as a bond on the Stratos-chain Hub, the unit and denomination of the asset is denoted as the `ustos`, or micro-STOS, where 1 STOS is considered 1000000ustos. The protocol doesn't use STOSfor bonds, only ustos.

#### Changing the value of `BondDenom`
Changing the `BondDenom` parameter will make any bond transactions with `ustos` fail and will require the new `BondDenom` parameter string in order for bond transactions to be successful. Changing this parameter is likely to have breaking changes for applications that offer staking and delegation functionality.

### 5. `HistoricalEntries`
The `HistoricalInfo` objects will be stored and pruned at each block such that the staking keeper persists only the `n` most recent historical info entries, defined by this [`HistoricalEntries`](https://github.com/cosmos/cosmos-sdk/blob/master/x/staking/spec/01_state.md#historicalinfo)staking module parameter.

### Technical Specifications

The `staking` module is responsible for supporting an advanced Proof of Stake (PoS) system. In this system, holders of the native staking token of the chain can become validators and can delegate tokens to validators, ultimately determining the effective validator set for the system.

The `staking` module contains the following parameters

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|----------------------------------------------------------------------------------------------------|
| UnbondingTime     | string (time ns) | "1814400000000000" (21days)|
| MaxValidators     | uint16           | 100               |
| KeyMaxEntries     | uint16           | 7                 |
| BondDenom         | string           | "ustos"           |
| HistoricalEntries | uint16           | 0                 |

### Current Parameters
The current parameter values can be queried with command. Here is the query command for all or some of current parameters' values
```
# Query the parameters of the staking process
stratos-chaincli query staking params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

### Example: changing all parameters from the `staking` module
```
 {
  "title": "Param-Change All Staking Params",
  "description": "This is a test to update all param-changes together in Staking Module",
  "changes": [
    {
      "subspace": "staking",
      "key": "MaxValidators",
      "value": 4
    },

    {
      "subspace": "staking",
      "key": "UnbondingTime",
      "value": "1209600000000000"
    },

    {
      "subspace": "staking",
      "key": "KeyMaxEntries",
      "value": 10
    },

    {
      "subspace": "staking",
      "key": "BondDenom",
      "value": "ustos"
    },

    {
      "subspace": "staking",
      "key": "HistoricalEntries",
      "value": 3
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

### Checking the current parameters of the `staking` module
```
root@2cc909b447ef:/stratos-chaind# ./stratos-chaincli query staking params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
unbonding_time: 336h0m0s  (14days)
max_validators: 4
max_entries: 10
historical_entries: 3
bond_denom: ustos
```
***

<a name="slashing"/>

## The `slashing` Module
The [`slashing` module](#slashing) is responsible for enabling the Stratos-chain Hub to penalize any validator for an attributable violation of protocol rules by slashing (ie. partially destroying) the bonded STOSs of their stake-backing. Penalties may include a) burning some amount of a staked bond and b) removing the ability to vote on future blocks and governance proposals for a period of time.

`slashing` currently has five parameters that may be modified by governance proposal
1. [`SignedBlocksWindow`](#1-SignedBlocksWindow) - 10000 (blocks)
2. [`MinSignedPerWindow`](#2-MinSignedPerWindow) - 0.050000000000000000 (proportion)
3. [`DowntimeJailDuration`](#3-DowntimeJailDuration) - 600000000000 (nanoseconds)
4. [`SlashFractionDoubleSign`](#4-SlashFractionDoubleSign) - 0.050000000000000000 (proportion)
5. [`SlashFractionDowntime`](#5-SlashFractionDowntime) - 0.000100000000000000 (proportion)

### 1. `SignedBlocksWindow`
Window for being offline without being slashed, in blocks.  `Stratos-chain` default: `10000`

If a validator in the active set is offline for `too long`, the validator will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least the [`DowntimeJailDuration`](#3-DowntimeJailDuration), 10 minutes in default.

There are two components to determine what is `too long`: `SignedBlocksWindow` and [`MinSignedPerWindow`](#2-MinSignedPerWindow). Since `MinSignedPerWindow` is 5% and `SignedBlocksWindow` is 10,000, a validator must have signed at least 5% of 10,000 blocks (500 out of 10,000) at any given time to comply with protocol rules. That means a validator that misses 9,500 consecutive blocks will be considered by the system to have committed a liveness violation. The time window for being offline without breaking system rules is proportional to this parameter.

### 2. `MinSignedPerWindow`
Minimum proportion of blocks signed per window without being slashed. `Stratos-chain` default: `0.050000000000000000`

The threshold-proportion of blocks is determined by this parameter, so the greater that `MinSignedPerWindow` is, the lower the tolerance for missed blocks by the system.

### 3. `DowntimeJailDuration`
The suspension time (aka `jail` time) for a validator that is offline `too long`, in nanoseconds. `Stratos-chain` default: `600000000000`

A validator in the active set that's offline for `too long`, besides being slashed, will be temporarily removed from the active set (aka `jailed`) for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration), which is 10 minutes (`600000000000` nanoseconds) in default. During this time, a validator is not able to sign blocks and its delegators will not earn staking rewards. After the `DowntimeJailDuration` period has passed, the validator operator may send an [`unjail]`((https://docs.cosmos.network/master/modules/slashing/03_messages.html#unjail)) transaction to resume validator operations.

### 4. `SlashFractionDoubleSign`
Proportion of stake-backing that is burned for equivocation (aka `double-signing`). `Stratos-chain` default: `0.050000000000000000`

A validator proven to have signed two blocks at the same height is considered to have committed equivocation, and the system will then permanently burn ("slash") that validator's total delegations (aka `stake-backing`) by `0.050000000000000000` (5%). All delegators to an offending validator will lose 5% of all STOSs delegated to this validator. At this point the validator will be "[`tombstoned`](https://docs.cosmos.network/master/modules/slashing/01_concepts.html)", which means the validator will be permanently removed from the active set of validators, and the validator's stake-backing will only be slashed one time (regardless of how many equivocations).

### 5. `SlashFractionDowntime`
Proportion of stake that is slashed for being offline `too long`. `Stratos-chain` default: `0.000100000000000000`

If a validator in the active set is offline for `too long`, the system will permanently burn ("slash") that validator's total delegations (aka `stake-backing`) by a `SlashFractionDowntime` of `0.000100000000000000` (0.01%). All delegators to an offending validator will lose 0.01% of all STOSs delegated to this validator. At this point the validator will be "[`jailed`](https://docs.cosmos.network/master/modules/slashing/03_messages.html#unjail)", which means the validator will be temporarily removed from the active set of validators so the validator's `stake-backing` will only be slashed one time.

# Technical Specifications

The `slashing` module enables blockchains to dis-incentivize any attributable action by a protocol-recognized actor with value at stake by penalizing them("slashing").

Penalties may include, but are not limited to

- Burning some amount of their stake
- Removing their ability to vote on future blocks and governance proposals for a period of time.

The `slashing` module contains the following parameters

| Key                     | Type    | Stratos-chain genesis setting   |
| ----------------------- | ---------------- | ---------------------- |
| SignedBlocksWindow      | string (int64)   | "10000"                |
| MinSignedPerWindow      | string (dec)     | "0.050000000000000000" |
| DowntimeJailDuration    | string (time ns) | "600000000000"   (10mins)      |
| SlashFractionDoubleSign | string (dec)     | "0.050000000000000000" |
| SlashFractionDowntime   | string (dec)     | "0.000100000000000000" |

### Example: changing all parameters from the `slashing` module
```
{
  "title": "Param-Change All slashing Params",
  "description": "This is a test to update all param-changes together in slashing Module",
  "changes": [
    {
      "subspace": "slashing",
      "key": "SignedBlocksWindow",
      "value": "10000"
    },

    {
      "subspace": "slashing",
      "key": "MinSignedPerWindow",
      "value": "0.050000000000000000"
    },

    {
      "subspace": "slashing",
      "key": "DowntimeJailDuration",
      "value": "600000000000"
    },

    {
      "subspace": "slashing",
      "key": "SlashFractionDoubleSign",
      "value": "0.050000000000000000"
    },

    {
      "subspace": "slashing",
      "key": "SlashFractionDowntime",
      "value": "0.000100000000000000"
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

### Checking the current parameters of the `slashing` module
```
root@2cc909b447ef:/mnt/hgfs/code/multinodes/stratos-chain$ ./build/stratos-chaincli query slashing params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
signed_blocks_window: 10000
min_signed_per_window: "0.050000000000000000"
downtime_jail_duration: 10m0s
slash_fraction_double_sign: "0.050000000000000000"
slash_fraction_downtime: "0.000100000000000000"
```

***

<a name="distribution"/>

## The `distribution` Module

The `distribution` module is responsible for distributing staking rewards between validators, delegators, and the Community Pool. `distribution` currently has four parameters that may be modified by governance proposal

1. [`communitytax`](#1-communitytax) - 0.020000000000000000 (proportion)
2. [`baseproposerreward`](#2-baseproposerreward) - 0.010000000000000000 (proportion)
3. [`bonusproposerreward`](#3-bonusproposerreward) - 0.040000000000000000 (proportion)
4. [`withdrawaddrenabled`](#4-withdrawaddrenabled) - true

### 1. `communitytax`
The proportion of staking rewards diverted to the community pool. `Stratos-chain` default: `0.020000000000000000`

Staking on the Stratos-chain Hub entitles participants to inflationary (aka `block`) rewards and transaction fees. A portion of these staking rewards is diverted to the community pool, which can be spent with a successful community-spend governance proposal. `communitytax` is the parameter that determines the proportion of staking rewards diverted to the community pool, which is in default `0.020000000000000000` (2%) of all staking rewards.

### 2. `baseproposerreward`
The fixed base reward bonus for the validator proposing a block, as a proportion of transaction fees. `Stratos-chain` default: `0.010000000000000000`

All validators in the active set share the rewards for producing a block equally, except for the proposer of a valid block: that validator receives a bonus of `0.010000000000000000` (1%) more in transaction fees. The proposer must include a minimum of 2/3 of precommit signatures from the other validators in the active set in order for the block to be valid and to receive the `baseproposerreward` bonus.

#### Notes
The Stratos-chain Hub transaction fee volume is proportionally very low in value compared to the inflationary block rewards, and until that changes, this parameter will likely have very little impact on validator behaviors. As fee volumes increase, the `baseproposerreward` bonus may incentivize delegations to the validator(s) with the greatest `stake-backing`.

### 3. `bonusproposerreward`
The maximum additional reward bonus for the validator proposing a block, as a proportion of transaction fees. `Stratos-chain` default: `0.040000000000000000`

All validators in the active set share the rewards for producing a block equally, except for the proposer of a valid block. If that validator includes more than a minimum of 2/3 of precommit signatures from the other validators in the active set, they are eligible to receive the `bonusproposerreward` of up to 4% (`0.040000000000000000`) in default, beyond the 1% `baseproposerreward`. The bonus proposer reward amount that a validator receives depends upon how many precommit signatures are included in the proposed block (additional to the requisite 2/3).

#### Notes
As fee volumes increase, the `bonusproposerreward` bonus may incentivize delegations to the validator(s) with the greatest `stake-backing`.


### 4. `withdrawaddrenabled`
Determines whether or not delegators may set a separate address for receiving staking rewards. `Stratos-chain` default: `true`.

Delegators can designate a separate withdrawal address (account) that receives staking rewards when `withdrawaddrenabled` is set to `true`. When `withdrawaddrenabled` is set to `false`, the delegator can no longer designate a separate address for withdrawals.

#### Notes
This parameter was set to `false` before transfers were enabled in order to prevent stake-holders from diverting their rewards to other addresses, i.e. to avoid a loophole that would enable STOS transfer via diverting staking rewards to a designated address. This parameter likely is only useful if [`sendenabled`](#1-sendenabled) is set to `false`.

When setting [`communitytax`](#1-communitytax), [`baseproposerreward`](#2-baseproposerreward), and [`bonusproposerreward`](#3-bonusproposerreward) parameters mentioned above, we need to be very careful about both each parameter and the total amount of them. A [`known bug`](https://github.com/cosmos/cosmos-sdk/issues/5808) associated with this module has been reported that would cause a chain to halt. For example, the chain's parameter values were changed to be
```
community_tax: "0.020000000000000000"
base_proposer_reward: "0.999000000000000000"
bonus_proposer_reward: "0.040000000000000000"
```
Though the system will not allow eg. `baseproposerreward` to be a value greater than 1.0, it will allow the [`communitytax`](#1-communitytax), [`baseproposerreward`](#2-baseproposerreward), and [`bonusproposerreward`](#3-bonusproposerreward) parameters values to total an amount greater than 1.00, which will apparently lead to panic and halt. 

## Technical Specifications

The `distribution` module enables a simple distribution mechanism that passively distributes rewards between validators and delegators. Collected rewards are pooled globally and divided out passively to validators and delegators. Each validator has the opportunity to charge commission to the delegators on the rewards collected on behalf of the delegators. Fees are collected directly into a global reward pool and validator proposer-reward pool.

The `distribution` module contains the following parameters

| Key           | Type   | Stratos-chain genesis setting      |
|---------------------|--------------|------------------------|
| communitytax        | string (dec) | "0.020000000000000000" |
| baseproposerreward  | string (dec) | "0.010000000000000000" |
| bonusproposerreward | string (dec) | "0.040000000000000000" |
| withdrawaddrenabled | bool         | true                   |

### Example: changing all parameters from the `distribution` module
```
{
  "title": "Param-Change All distribution Params",
  "description": "This is a test to update all param-changes together in distribution Module",
  "changes": [
    {
      "subspace": "distribution",
      "key": "communitytax",
      "value": "0.020000000000000000"
    },

    {
      "subspace": "distribution",
      "key": "baseproposerreward",
      "value": "0.010000000000000000"
    },

    {
      "subspace": "distribution",
      "key": "bonusproposerreward",
      "value": "0.040000000000000000"
    },

    {
      "subspace": "distribution",
      "key": "withdrawaddrenabled",
      "value": true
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

### Checking the current parameters of the `distribution` module
```
root@9ea7c19ae1d5:/stratos-chaind# ./build/stratos-chaincli query distribution params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
community_tax: "0.020000000000000000"
base_proposer_reward: "0.010000000000000000"
bonus_proposer_reward: "0.040000000000000000"
withdraw_addr_enabled: true
```

***

<a name="crisis"/>

## The `crisis` Module

The `crisis` module is responsible for halting the Stratos-chain Hub if an invariant is broken. `crisis` currently has one parameter that may be modified by governance proposal
1. [`ConstantFee`](#1-ConstantFee) - 1333000000ustos (micro-STOS)

### 1. `ConstantFee`
The amount required to send a message to halt the Stratos-chain if an invariant is broken, in micro-STOS. `Stratos-chai` default: `1333000000ustos`

A Stratos-chain account (address) can send a transaction message that will halt the Stratos-chain if an invariant is broken. An example of this would be if all of the account balances in total did not equal the total supply. This kind of transaction could consume excessive amounts of gas to compute, beyond the maximum allowable block gas limit. `ConstantFee` makes it possible to bypass the gas limit in order to process this transaction, while setting a cost to dis-incentivize using the function to attack the network. The cost of the transaction is `1333000000` `ustos` (1,333 STOS) and will effectively not be paid if the chain halts due to a broken invariant (which similar to being refunded). If the invariant is not broken, then `ConstantFee` will be paid.

# Technical Specifications

The `crisis` module is responsible for halting the blockchain under the circumstance that a blockchain invariant is broken. Invariants can be registered with the application during the application initialization process.

The `crisis` module contains the following parameter

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| ConstantFee | object (coin) | {"denom":"ustos","amount":"1333000000"} |

### Example: changing all parameters from the `crisis` module
```
{
  "title": "Param-Change All crisis Params",
  "description": "This is a test to update all param-changes together in crisis Module",
  "changes": [
    {
      "subspace": "crisis",
      "key": "ConstantFee",
      "value": {
        "denom": "ustos",
        "amount": "1333000000"
      }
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

### Checking the current parameters of the `crisis` module
```
root@9ea7c19ae1d5:/stratos-chaind# 
```

***

<a name="mint"/>

## The `mint` Module

The `mint` module is responsible for enabling the Stratos-chain Hub to have a flexible inflation rate that depends upon a [bonded stake ratio target](#5-GoalBonded). `mint` currently has six parameters that may be modified by governance proposal

1. [`MintDenom`](#1-MintDenom) - ustos(micro-STOS)
2. [`InflationRateChange`](#2-InflationRateChange) - 0.130000000000000000 (proportion)
3. [`InflationMax`](#3-InflationMax) - 0.200000000000000000 (proportion)
4. [`InflationMin`](#4-InflationMin) - 0.070000000000000000 (proportion)
5. [`GoalBonded`](#5-GoalBonded) - 0.670000000000000000 (proportion)
6. [`BlocksPerYear`](#6-BlocksPerYear) - 4360000 (blocks)

### 1. `MintDenom`
Type of asset/coin that the Stratos-chain Hub mints. `Stratos-chain` default: `ustos`.

This is the type of asset (aka coin) that is being minted. The Stratos-chain Hub produces `ustos`, or micro-STOS, where 1,000,000 ustos is equivalent to 1 STOS.

### 2. `InflationRateChange`
A factor of and limit to the speed at which the Stratos-chain Hub's inflation rate changes. `Stratos-chain` default: `0.130000000000000000`

Stratos-chain Hub's inflation rate can change faster or slower, depending on staking participation, and is limited to a minimum of 7% and maximum of 20%. The inflation rate cannot increase or decrease faster than 13% per year (`InflationRateChange`). The speed that the inflation rate changes depends upon the two factors
* How far away the *current staking participation ratio* is from [`GoalBonded`](#5-GoalBonded) (67%)
* The value of `InflationRateChange`, which is `0.130000000000000000` (13%)
```
inflationRateChangePerYear = (1 - bondedRatio/params.GoalBonded) * params.InflationRateChange
```
The inflation rate increases when under 67% of the token supply is staking, and it will take less time to reach the maximum of rate of 20% inflation if (for example) 30% of the token supply is staking than if 50% is staking. The Stratos-chain Hub's inflation rate is tied to its staking participation ratio in order to make staking more or less desirable, since most of the Hub's inflation is used to fund staking rewards. If the speed of inflation responds more strongly to staking participation, it could be that staking behavior will also respond more strongly.

### 3. `InflationMax`
The maximum rate that the Stratos-chain Hub can mint new STOSs, proportional to the supply. `Stratos-chain` default: `0.200000000000000000`

The maximum rate that the Stratos-chain Hub can be set to mint new STOSs is determined by `InflationMax`, which is 20% (`0.200000000000000000`) of the STOS supply per year and based on the assumption that there are 4,855,015 blocks produced per year ([`BlocksPerYear`](#6-BlocksPerYear)). If the Stratos-chain Hub's staking ratio (i.e. the number of STOSs staked vs total supply) remains below [`GoalBonded`](#5-GoalBonded)(67%) for long enough, its inflation setting will eventually reach this maximum.

#### Notes
The effective rate of inflation tends to be different than the set rate of inflation because inflation is dependent upon the number of blocks produced per year. If blocks are produced more slowly than 6.50 seconds per block, then fewer than the assumed 4,855,015 will be produced per year, and effectively inflation will be lower than the set rate. If blocks are produced more quickly than 6.50 seconds per block, then more than the assumed 4,855,015 will be produced per year, and effectively inflation will be higher than the set rate.

### 4. `InflationMin`
The minimum rate that the Stratos-chain Hub can mint new STOSs, proportional to the supply. `Stratos-chain` default: `0.070000000000000000`

The minimum rate that the Stratos-chain Hub can be set to mint new STOSs is determined by `InflationMin`, which is 7% (`0.070000000000000000`) of the STOS supply per year and based on the assumption that there are 4,360,000 blocks produced per year ([`BlocksPerYear`](#6-BlocksPerYear)). If the Stratos-chain Hub's staking ratio (i.e. the number of STOSs staked vs total supply) remains above [`GoalBonded`](#5-GoalBonded)(67%) for long enough, its inflation setting will eventually reach this minimum.

### 5. `GoalBonded`
The target proportion of staking participation, relative to the STOS supply. `Stratos-chain` default: `0.670000000000000000`

`GoalBonded` is the target proportion of staking participation, relative to the STOS supply. Currently the goal of the system's design is to have 67% (`0.670000000000000000`) of the total STOS supply bonded and participating in staking. When over 67% of the supply is staked, the inflation set rate begins decreasing at a maximum yearly rate of [`InflationRateChange`](#2-InflationRateChange) until it reaches and remains at the [`InflationMin`](#4-InflationMin) of 7%. When under 67% of the supply is staked, the inflation set rate begins increasing at a maximum yearly rate of [`InflationRateChange`](#2-InflationRateChange) until it reaches and remains at the [`InflationMax`](#3-InflationMax) of 20%.

### 6. `BlocksPerYear`
The system's assumed number of blocks that the Stratos-chain Hub will produce in one year. `Stratos-chain` default: 4360000

`BlocksPerYear` is the setting for the system's assumed number of blocks that the Stratos-chain Hub will produce in one year. `BlocksPerYear` is currently set at  `4360000` and the network's inflationary behavior was aligned with its settings when the average block time is 7.24 seconds over one year.

### Technical Specifications

The `mint` module was designed to allow for a flexible inflation rate determined by market demand, targeting a particular bonded-stake ratio, and effect a balance between market liquidity and staked supply.

In order to best determine the appropriate market rate for inflation rewards, a moving change rate is used. The moving change rate mechanism ensures that if the % bonded is either over or under the goal %-bonded, the inflation rate will adjust to further incentivize or dis-incentivize being bonded, respectively. Setting the goal %-bonded at less than 100% encourages the network to maintain some non-staked tokens in order to help provide some liquidity.

It can be broken down in the following way

- If the inflation rate is below the goal %-bonded the inflation rate will increase until a maximum value is reached
- If the goal % bonded (67% in Stratos-chain Hub) is maintained, then the inflation rate will stay constant
- If the inflation rate is above the goal %-bonded the inflation rate will decrease until a minimum value is reached

The `mint` module contains the following parameters

| Key           | Type   | Stratos-chain genesis setting                |
| ----------------------- | ---------------- | ---------------------- |
| MintDenom           | string          | "ustos"                |
| InflationRateChange | string (dec)    | "0.130000000000000000" |
| InflationMax        | string (dec)    | "0.200000000000000000" |
| InflationMin        | string (dec)    | "0.070000000000000000" |
| GoalBonded          | string (dec)    | "0.670000000000000000" |
| BlocksPerYear       | string (uint64) | "4360000"              |

### Example: changing all parameters from the `mint` module
```
{
  "title": "Param-Change All mint Params",
  "description": "This is a test to update all param-changes together in mint Module",
  "changes": [
    {
      "subspace": "mint",
      "key": "MintDenom",
      "value": "ustos"
    },

    {
      "subspace": "mint",
      "key": "InflationRateChange",
      "value": 	"0.130000000000000000"
    },

    {
      "subspace": "mint",
      "key": "InflationMax",
      "value": 	"0.200000000000000000"
    },
    {
      "subspace": "mint",
      "key": "InflationMin",
      "value": 	"0.070000000000000000"
    },

    {
      "subspace": "mint",
      "key": "BlocksPerYear",
      "value": 	"4360000"
    },

    {
      "subspace": "mint",
      "key": "GoalBonded",
      "value": "0.670000000000000000"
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

### Checking the current parameters of the `mint` module
```
root@9ea7c19ae1d5:/stratos-chaind# ./build/stratos-chaincli query mint params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
mint_denom: ustos
inflation_rate_change: "0.130000000000000000"
inflation_max: "0.200000000000000000"
inflation_min: "0.070000000000000000"
goal_bonded: "0.670000000000000000"
blocks_per_year: 4360000
```