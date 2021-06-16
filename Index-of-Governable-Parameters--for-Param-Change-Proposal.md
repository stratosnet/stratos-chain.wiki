# Overview

Modules active in the Stratos-chain Hub with parameters that may be altered via governance proposal:

* [`auth`](#auth): Authentication of accounts and transactions
* [`bank`](#bank): Token transfer functionalities
* [`gov`](#gov): On-chain governance proposals and voting
* [`staking`](#staking): Proof-of-stake layer
* [`slashing`](#slashing): Validator punishment mechanisms
* [`distribution`](#distribution): Fee distribution and staking token provision distribution
* [`crisis`](#crisis): Halting the blockchain under certain circumstances
* [`mint`](#mint):  Creation of new units of staking token

Prior to sending the transaction that submits the proposal on-chain, a JSON file(eg. paramchanges.json) must be created. This file will contain the information that will be stored on-chain as the governance proposal. For each param-change proposal, there are six components:

* [`title`](#title): the distinguishing name of the proposal, typically the way the that explorers list proposals
* [`description`](#description): the body of the proposal that further describes what is being proposed and details surrounding the proposal
* [`subspace`](#subspace): the Stratos-chain Hub module with the parameter that is being changed
* [`key`](#key): the parameter that will be changed
* [`value `](#value ): the value of the parameter that will be changed by the governance mechanism
* [`deposit`](#deposit): the value of the parameter is an array(Coins). A simple `deposit` looks like: 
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

Then, use the following command to submit this param-change proposal

```
stratos-chaincli tx gov submit-proposal param-change patn/to/paramchanges.json --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
```

# Stratos-chain Hub - Index of Parameters

<a name="auth"/>

## The `auth` Module
The `auth` module is responsible for authenticating accounts and transactions. `auth` currently has five parameters that may be modified by governance proposal:
1. [`MaxMemoCharacters`](#1-maxmemocharacters) - 512
2. [`TxSigLimit`](#2-txsiglimit) - 7
3. [`TxSizeCostPerByte`](#3-txsizecostperbyte) - 10
4. [`SigVerifyCostED25519`](#4-sigverifycosted25519) - 590
5. [`SigVerifyCostSecp256k1`](#5-sigverifycostsecp256k1) - 1000

### 1. `MaxMemoCharacters`
The character limit for each transaction memo.  `Stratos-chain` default: `512`

There is an option to include a "memo," or additional information (data) to Cosmos Hub transactions, whether sending funds, delegating, voting, or other transaction types. This parameter limits the number of characters that may be included in the memo line of each transaction.

### 2. `TxSigLimit`
The max number of signatures per transaction. `Stratos-chain` default: `7`

Users and applications may create multisignature (aka multisig) accounts. These accounts require more than one signature to generate a transaction. This parameter limits the number of signatures in a transaction.

### 3. `TxSizeCostPerByte`
Sets the cost of transactions, in units of gas. It is used to compute the gas-unit consumption for each transaction.`Stratos-chain` default: `10`

### 4. `SigVerifyCostED25519`
The cost for verifying ED25519 signatures, in units of gas. `Stratos-chain` default: `590`

Ed25519 is the EdDSA cryptographic signature scheme (using SHA-512 (SHA-2) and Curve25519) that is used by Cosmos Hub validators. `SigVerifyCostED25519` is the gas (ie. computational) cost for verifying ED25519 signatures, and ED25519-based transactions are not currently accepted by the Stratos-chain Hub.

#### Notes
Ed25519 signatures are not currently being accepted by the Cosmos Hub. Ed25519 signatures will be verified and can be considered valid, so the gas to verify them will be consumed. However, the transaction itself will be rejected.

### 5. `SigVerifyCostSecp256k1`
The cost for verifying Secp256k1 signatures, in units of gas. `Stratos-chain` default: `1000`

Secp256k1 is an elliptic curve domain parameter for cryptographic signatures used by user accounts in the Stratos-chain Hub. `SigVerifyCostSecp256k1` is the gas cost for verifying Secp256k1 signatures. Practically all Stratos-chain Hub transactions require Secp256k1 signature verifications.

#### Notes
There should be a better understanding of what the potential implications are for changing `SigVerifyCostSecp256k1`. For example, gas calculations are important because blocks have a gas limit. Transactions could be rejected for exceeding the block gas limit, breaking application functionality or perhaps preventing addresses controlled by multiple signatures from moving funds.

# Technical Specifications

The `auth` module is responsible for specifying the base transaction and account types for an application, since the SDK itself is agnostic to these particulars. It contains the ante handler, where all basic transaction validity checks (signatures, nonce, auxiliary fields) are performed, and exposes the account keeper, which allows other modules to read, write, and modify accounts.

The `auth` module contains the following parameters:

| Key                    | Type            | Stratos-chain genesis setting|
|------------------------|-----------------|---------|
| MaxMemoCharacters      | string (uint64) | "512"   |
| TxSigLimit             | string (uint64) | "7"     |
| TxSizeCostPerByte      | string (uint64) | "10"    |
| SigVerifyCostED25519   | string (uint64) | "590"   |
| SigVerifyCostSecp256k1 | string (uint64) | "1000"  |

***
<a name="bank"/>

## The `bank` Module
The `bank` module is responsible for token transfer functionalities. `bank` currently has one parameter that may be modified by governance proposal:
1. [`sendenabled`](#1-sendenabled) - true

### 1. `sendenabled`
Token transfer functionality. `Stratos-chain` default: `true`

Transfer functionality may be disabled and enabled via governance proposal. Setting the `sendenabled` parameter to `true` will enable STOSs to be transferred between accounts.

### Technical Specifications

The `bank` module is responsible for handling multi-asset coin transfers between accounts and tracking special-case pseudo-transfers, which must work differently with particular kinds of accounts (notably delegating/undelegating for vesting accounts). It exposes several interfaces with varying capabilities for secure interaction with other modules, which must alter user balances.

The `bank` module contains the following parameter:

| Key                    | Type            | Stratos-chain genesis setting|
|------------------------|-----------------|---------|
| sendenabled            | bool            | true    |


***
<a name="gov"/>

## The `gov` Module
The `gov` module is responsible for on-chain governance proposals and voting functionality. `gov` currently has three parameters with six subkeys that may be modified by governance proposal:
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
The minimum deposit required for a proposal to enter the [voting period](#votingperiod), in `micro-STOSs`. `Stratos-chain` default: `512000000`

Prior to a governance proposal entering the [voting period](#votingperiod) (ie. for the proposal to be voted upon), there must be at least a minimum number of ATOMs deposited. Anyone may contribute to this deposit. Deposits of passed and failed proposals are returned to the contributors. Deposits are burned when proposals 1) [expire](#maxdepositperiod), 2) fail to reach [quorum](#quorum), or 3) are [vetoed](#veto). This parameter subkey value represents the minimum deposit required for a proposal to enter the [voting period](#votingperiod) in `micro-STOSs`, where `512000000ustos` is equivalent to 512 STOS.

#### `max_deposit_period`
The maximum amount of time that a proposal can accept deposit contributions before expiring, in nanoseconds. `Stratos-chain` default: `1209600000000000`= `14 days`

Prior to a governance proposal entering the [voting period](#votingperiod), there must be at least a minimum number of STOSs deposited. This parameter subkey value represents the maximum amount of time that the proposal has to reach the minimum deposit amount before expiring. The maximum amount of time that a proposal can accept deposit contributions before expiring is currently `1209600000000000` nanoseconds or 14 days. If the proposal expires, any deposit amounts will be burned.


### 2. `votingparams`
#### `voting_period`
The maximum amount of time that a proposal can accept votes before the voting period concludes, in nanoseconds. `Stratos-chain` default: `1209600000000000`

Once a governance proposal enters the voting period, there is a maximum period of time that may elapse before the voting period concludes. This parameter subkey value represents the maximum amount of time that the proposal has to accept votes, which is currently `1209600000000000` nanoseconds or 14 days. If the proposal vote does not reach quorum (ie. 40% of the network's voting power is participating) before this time, any deposit amounts will be burned and the proposal's outcome will not be considered to be valid. Voters may change their vote any number of times before the voting period ends. This voting period is currently the same for any kind of governance proposal.
 
### 3. `tallyparams`
#### `quorum`
The minimum proportion of network voting power required for a governance proposal's outcome to be considered valid. `Stratos-chain` default: `0.400000000000000000`

Quorum is required for the outcome of a governance proposal vote to be considered valid and for deposit contributors to recover their deposit amounts, and this parameter subkey value represents the minimum value for quorum. Voting power, whether backing a vote of 'yes', 'abstain', 'no', or 'no-with-veto', counts toward quorum. If the proposal vote does not reach quorum (ie. 40% of the network's voting power is participating) before this time, any deposit amounts will be burned and the proposal outcome will not be considered to be valid.


#### `threshold`
The minimum proportion of participating voting power required for a governance proposal to pass. `Stratos-chain` default: `0.500000000000000000`

A simple majority 'yes' vote (ie. 50% of participating voting power) is required for a governance proposal vote to pass. Though necessary, a simple majority 'yes' vote may not be sufficient to pass a proposal in two scenarios:
1. Failure to reach [quorum](#quorum) of 40% network power or
2. A 'no-with-veto' vote of 33.4% of participating voting power or greater.

If a governance proposal passes, deposit amounts are returned to contributors. If a text-based proposal passes, nothing is enacted automatically, but there is a social expectation that participants will co-ordinate to enact the commitments signaled in the proposal. If a parameter change proposal passes, the protocol parameter will automatically change immediately after the [voting period](#votingperiod) ends, and without the need to run new software. If a community-spend proposal passes, the Community Pool balance will decrease by the number of ATOMs indicated in the proposal and the recipient's address will increase by this same number of STOSs immediately after the voting period ends.

#### `veto`
The minimum proportion of participating voting power to veto (ie. fail) a governance proposal. `Stratos-chain` default: `0.334000000000000000`

Though a simple majority 'yes' vote (ie. 50% of participating voting power) is required for a governance proposal vote to pass, a 'no-with-veto' vote of 33.4% of participating voting power or greater can override this outcome and cause the proposal to fail. This enables a minority group representing greater than 1/3 of voting power to fail a proposal that would otherwise pass.

### Technical Specifications

The `gov` module is responsible for the on-chain governance system. In this system, holders of the native staking token of the chain may vote on proposals on a 1-token per 1-vote basis. Next is a list of features the module currently supports:

- **Proposal submission**: Users can submit proposals with a deposit. Once the minimum deposit is reached, proposal enters voting period
- **Vote**: Participants can vote on proposals that reached MinDeposit
- **Inheritance and penalties**: Delegators inherit their validator's vote if they don't vote themselves.
- **Claiming deposit**: Users that deposited on proposals can recover their deposits if the proposal was accepted OR if the proposal never entered voting period.

The `gov` module contains the following parameters:

| Key           | Type     | Stratos-chain genesis setting                                                                     |
|---------------|--------  |:----------------------------------------------------------------------------------------------------|
| depositparams | object   | {"min_deposit":[{"denom":"ustos","amount":"512000000"}],"max_deposit_period":"1209600000000000"}     |
| **Subkeys** |
| min_deposit        | array (coins)      | [{"denom":"ustos","amount":"512000000"}] |
| max_deposit_period | string (time ns)   | "1209600000000000"                       |

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| votingparams  | object | {"voting_period":"1209600000000000"}     |
| **Subkey** |
| voting_period      | string (time ns) | "1209600000000000" |

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| depositparams | object | {"min_deposit":[{"denom":"ustos","amount":"512000000"}],"max_deposit_period":"1209600000000000"}     |
| **Subkeys** |
| quorum             | string (dec)     | "0.400000000000000000" |
| threshold          | string (dec)     | "0.500000000000000000"                       |
| veto               | string (dec)     | "0.334000000000000000" |

__NOTE__: The governance module contains parameters that are objects unlike other
modules. If only a subset of parameters are desired to be changed, only they need
to be included and not the entire parameter object structure.

### Current Parameters
The current parameter values (in case they were modified via governance proposal post-launch) can be queried with command. Here is the query command for all or some of current parameters' values :
```
# Query the parameters of the governance process:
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
The `staking` module is responsible for the proof of stake (PoS) layer of the Stratos-chain. `staking` currently has four parameters that may be modified by governance proposal:
1. [`UnbondingTime`](#1-UnbondingTime) - 1814400000000000 (nanoseconds) = 1814400seconds = 21days
2. [`MaxValidators`](#2-MaxValidators) - 100
3. [`KeyMaxEntries`](#3-KeyMaxEntries) - 7
4. [`BondDenom`](#4-BondDenom) - ustos(micro-STOS)

### 1. `UnbondingTime`
The time duration required for bonded STOSs to unbond and become transferrable, in nanoseconds.  `Stratos-chain` default: `1814400000000000`, 21days.

In order to participate as a Stratos-chain Hub validator or delegator, STOSs must be bonded (also known as staking). Once bonded, STOSs are locked by the protocol and are no longer transferrable. When STOS unbonding is initiated, the `UnbondingTime` of 1814400000000000 nanoseconds (21 days) duration must pass before the STOSs will be unlocked and transferrable.

#### NOTE:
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

### Technical Specifications

The `staking` module is responsible for supporting an advanced Proof of Stake (PoS) system. In this system, holders of the native staking token of the chain can become validators and can delegate tokens to validators, ultimately determining the effective validator set for the system.

The `staking` module contains the following parameters:

| Key           | Type   | Stratos-chain genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| UnbondingTime     | string (time ns) | "1814400000000000" |
| MaxValidators     | uint16           | 100               |
| KeyMaxEntries     | uint16           | 7                 |
| BondDenom         | string           | "ustos"           |

### Current Parameters
The current parameter values can be queried with command. Here is the query command for all or some of current parameters' values :
```
# Query the parameters of the staking process:
stratos-chaincli query staking params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

### Example: changing all parameters from the `staking` module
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

### Checking the current parameters of the `staking` module
```
root@9ea7c19ae1d5:/stratos-chaind# ./stratos-chaincli query staking params --home=node0/stratos-chaincli --chain-id=test-chain-localnet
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

<a name="slashing"/>

## The `slashing` Module
The [`slashing` module](#slashing) is responsible for enabling the Stratos-chain Hub to penalize any validator for an attributable violation of protocol rules by slashing (ie. partially destroying) the bonded STOSs of their stake-backing. Penalties may include a) burning some amount of a staked bond and b) removing the ability to vote on future blocks and governance proposals for a period of time.

`slashing` currently has five parameters that may be modified by governance proposal:
1. [`SignedBlocksWindow`](#1-SignedBlocksWindow) - 10000 (blocks)
2. [`MinSignedPerWindow`](#2-MinSignedPerWindow) - 0.050000000000000000 (proportion)
3. [`DowntimeJailDuration`](#3-DowntimeJailDuration) - 600000000000 (nanoseconds)
4. [`SlashFractionDoubleSign`](#4-SlashFractionDoubleSign) - 0.050000000000000000 (proportion)
5. [`SlashFractionDowntime`](#5-SlashFractionDowntime) - 0.000100000000000000 (proportion)

### 1. `SignedBlocksWindow`
Window for being offline without being slashed, in blocks.  `Stratos-chain` default: `10000`

If a validator in the active set is offline for `too long`, the validator will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least the [`DowntimeJailDuration`](#3-DowntimeJailDuration), 10 minutes in default.

There are two components to determine what is `too long`: `SignedBlocksWindow` and [`MinSignedPerWindow`](#2-MinSignedPerWindow). Since `MinSignedPerWindow` is 5% and `SignedBlocksWindow` is 10,000, a validator must have signed at least 5% of 10,000 blocks (500 out of 10,000) at any given time to comply with protocol rules. That means a validator that misses 9,500 consecutive blocks will be considered by the system to have committed a liveness violation. The time window for being offline without breaking system rules is proportional to this parameter.

### Potential implications
#### Decreasing the value of `SignedBlocksWindow`
Decreasing the value of the `SignedBlocksWindow` parameter will decrease the window for complying with the system's liveness rules. This will make it more likely that offline validators will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration). While out of the active set, the votes of the validator and its delegators do not count toward governance proposals.

**Example:**

If we pass a proposal to cut `SignedBlocksWindow` in half from 10,000 to 5,000 blocks, what happens?

Validators must now sign at least 5% of 5,000 blocks, which is 250 blocks. That means that a validator that misses 4,750 consecutive blocks will be considered by the system to have committed a liveness violation, where previously 9,500 consecutive blocks would need to have been missed to violate these system rules.

That's ~9.25 hours instead of ~18.5 hours, assuming 7s block times.

#### Increasing the value of `SignedBlocksWindow`
Increasing the value of the `SignedBlocksWindow` parameter will increase the window for complying with the system's liveness rules. This will make it less likely that offline validators will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration).

**Example:**

If we pass a proposal to double `SignedBlocksWindow` from 10,000 to 20,000 blocks, what happens?

Validators must now sign at least 5% of 20,000 blocks, which is 1000 blocks. That means that a validator that misses 19,000 consecutive blocks will be considered by the system to have committed a liveness violation, where previously 9,500 consecutive blocks would need to have been missed to violate these system rules.

That's ~37 hours instead of ~18.5 hours, assuming 7s block times.

## 2. `MinSignedPerWindow`
### Minimum proportion of blocks signed per window without being slashed.
#### `cosmoshub-3` default: `0.050000000000000000`

If a validator in the active set is offline for too long, the validator will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least the [`DowntimeJailDuration`](#3-DowntimeJailDuration), which is 10 minutes.

How long is being offline for too long? There are two components: [`SignedBlocksWindow`](#1-SignedBlocksWindow) and `MinSignedPerWindow`. Since `MinSignedPerWindow` is 5% and `SignedBlocksWindow` is 10,000, a validator must have signed at least 5% of 10,000 blocks (500 out of 10,000) at any given time to comply with protocol rules. That means a validator that misses 9,500 consecutive blocks will be considered by the system to have committed a liveness violation. The threshold-proportion of blocks is determined by this parameter, so the greater that `MinSignedPerWindow` is, the lower the tolerance for missed blocks by the system.

All in Bits has published more about liveness [here](https://docs.cosmos.network/master/modules/slashing/04_begin_block.html).

### Potential implications
#### Decreasing the value of `MinSignedPerWindow`
Decreasing the value of the `MinSignedPerWindow` parameter will increase the threshold for complying with the system's liveness rules. This will make it less likely that offline validators will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration). While out of the active set, the votes of the validator and its delegators do not count toward governance proposals.

**Example:**

If we pass a proposal to cut `MinSignedPerWindow` in half from `0.050000000000000000` (5%) to `0.025000000000000000` (2.5%), what happens?

Validators must now sign at least 2.5% of 10,000 blocks, which is 250 blocks. That means that a validator that misses 9,750 consecutive blocks will be considered by the system to have committed a liveness violation, where previously 9,500 consecutive blocks would need to have been missed to violate these system rules.

That's ~19 hours instead of ~18.5 hours, assuming 7s block times.

#### Increasing the value of `MinSignedPerWindow`
Increasing the value of the `MinSignedPerWindow` parameter will decrease the threshold for complying with the system's liveness rules. This will make it more likely that offline validators will be slashed by [`SlashFractionDowntime`](#5-SlashFractionDowntime) and temporarily removed from the active set for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration). While out of the active set, the votes of the validator and its delegators do not count toward governance proposals.

**Example:**

If we pass a proposal to double the `MinSignedPerWindow` from `0.050000000000000000` (5%) to `0.100000000000000000` (10%), what happens?

Validators must now sign at least 10% of 10,000 blocks, which is 1000 blocks. That means that a validator that misses 9,000 consecutive blocks will be considered by the system to have committed a liveness violation, where previously 9,500 consecutive blocks would need to have been missed to violate these system rules.

That's ~17.5 hours instead of ~18.5 hours, assuming 7s block times.

## 3. `DowntimeJailDuration`
### The suspension time (aka jail time) for a validator that is offline too long, in nanoseconds.
#### `cosmoshub-3` default: `600000000000`

A validator in the active set that's offline for too long, besides being slashed, will be temporarily removed from the active set (aka "[jailed](https://docs.cosmos.network/master/modules/slashing/03_messages.html#unjail)") for at least [`DowntimeJailDuration`](#3-DowntimeJailDuration), which is 10 minutes (`600000000000` nanoseconds). During this time, a validator is not able to sign blocks and its delegators will not earn staking rewards. After the `DowntimeJailDuration` period has passed, the validator operator may send an "[unjail](https://docs.cosmos.network/master/modules/slashing/03_messages.html#unjail)" transaction to resume validator operations.

All in Bits has published more about liveness [here](https://docs.cosmos.network/master/modules/slashing/04_begin_block.html).

### Potential implications
#### Decreasing the value of `DowntimeJailDuration`
Decreasing the value of the `DowntimeJailDuration` parameter will require a validator to wait less time before resuming validator operations. During this time, a validator is not able to sign blocks and its delegators will not earn staking rewards.

#### Increasing the value of `DowntimeJailDuration`
Increasing the value of the `DowntimeJailDuration` parameter will require a validator to wait more time before resuming validator operations. During this time, a validator is not able to sign blocks and its delegators will not earn staking rewards.


## 4. `SlashFractionDoubleSign`
### Proportion of stake-backing that is bruned for equivocation (aka double-signing).
#### `cosmoshub-3` default: `0.050000000000000000`

A validator proven to have signed two blocks at the same height is considered to have committed equivocation, and the system will then permanently burn ("slash") that validator's total delegations (aka stake-backing) by `0.050000000000000000` (5%). All delegators to an offending validator will lose 5% of all ATOMs delegated to this validator. At this point the validator will be "[tombstoned](https://docs.cosmos.network/master/modules/slashing/01_concepts.html)," which means the validator will be permanently removed from the active set of validators, and the validator's stake-backing will only be slashed one time (regardless of how many equivocations).

### Potential implications
#### Decreasing the value of `SlashFractionDoubleSign`
Decreasing the value of the `SlashFractionDoubleSign` parameter will lessen the penalty for equivocation, and offending validators will have a smaller proportion of their stake-backing burned. This may reduce the motivation for operators to ensure that their validators are secure.

#### Increasing the value of `SlashFractionDoubleSign`
Increasing the value of the `SlashFractionDoubleSign` parameter will heighten the penalty for equivocation, and offending validators will have a larger proportion of their stake-backing burned. This may increase the motivation for operators to ensure that their validators are secure.

## 5. `SlashFractionDowntime`
### Proportion of stake that is slashed for being offline too long.
#### `cosmoshub-3` default: `0.000100000000000000`

If a validator in the active set is offline for too long, the system will permanently burn ("slash") that validator's total delegations (aka stake-backing) by a `SlashFractionDowntime` of `0.000100000000000000` (0.01%). All delegators to an offending validator will lose 0.01% of all ATOMs delegated to this validator. At this point the validator will be "[jailed](https://docs.cosmos.network/master/modules/slashing/03_messages.html#unjail)," which means the validator will be temporarily removed from the active set of validators so the validator's stake-backing will only be slashed one time.

### Potential implications
#### Decreasing the value of `SlashFractionDowntime`
Decreasing the value of the `SlashFractionDowntime` parameter will lessen the penalty for liveness violations, and offending validators will have a smaller proportion of their stake-backing burned. This may reduce the motivation for operators to ensure that their validators are online.

#### Increasing the value of `SlashFractionDowntime`
Increasing the value of the `SlashFractionDowntime` parameter will heighten the penalty for liveness violations, and offending validators will have a larger proportion of their stake-backing burned. This may increase the motivation for operators to ensure that their validators are online.


# Technical Specifications

The `slashing` module enables Cosmos SDK-based blockchains to disincentivize any attributable action
by a protocol-recognized actor with value at stake by penalizing them("slashing"").

Penalties may include, but are not limited to:

- Burning some amount of their stake
- Removing their ability to vote on future blocks and governance proposals for a period of time.

The `slashing` module contains the following parameters:

| Key           | Type   | Stratos-chain genesis setting                |
| ----------------------- | ---------------- | ---------------------- |
| SignedBlocksWindow      | string (int64)   | "10000"                |
| MinSignedPerWindow      | string (dec)     | "0.050000000000000000" |
| DowntimeJailDuration    | string (time ns) | "600000000000"         |
| SlashFractionDoubleSign | string (dec)     | "0.050000000000000000" |
| SlashFractionDowntime   | string (dec)     | "0.000100000000000000" |


***

## The `distribution` Module
The [`distribution` module](#gov) is responsible for distributing staking rewards between validators, delegators, and the Community Pool.
1. [`communitytax`](#gov) - 0.020000000000000000 (proportion)
2. [`baseproposerreward`](#gov) - 0.010000000000000000 (proportion)
3. [`bonusproposerreward`](#gov) - 0.040000000000000000 (proportion)
4. [`withdrawaddrenabled`]((#gov) - true
***

## The `crisis` Module
The [`crisis` module](#gov) is responsible for halting the Cosmos Hub if an invariant is broken.
1. [`ConstantFee`](#gov) - 1333000000uatom (micro-ATOM)
***

## The `mint` Module
The [`mint` module](#gov) is responsible for enabling the Cosmos Hub to have a flexible inflation rate that depends upon a bonded stake ratio target (`GoalBonded`).
1. [`MintDenom`](#gov) - uatom (micro-ATOM)
2. [`InflationRateChange`](#gov) - 0.130000000000000000 (proportion)
3. [`InflationMax`](#gov) - 0.200000000000000000 (proportion)
4. [`InflationMin`](#gov) - 0.070000000000000000 (proportion)
5. [`GoalBonded`](#gov) - 0.670000000000000000 (proportion)
6. [`BlocksPerYear`](#gov) - 4855015 (blocks)