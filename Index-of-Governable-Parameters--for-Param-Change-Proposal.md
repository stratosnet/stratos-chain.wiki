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
## The `auth` Module
The [`auth` module](#auth) is responsible for authenticating accounts and transactions.
1. [`MaxMemoCharacters`](#auth_MaxMemoCharacters) - 512
2. [`TxSigLimit`](#auth_MaxMemoCharacters) - 7
3. [`TxSizeCostPerByte`](#auth_MaxMemoCharacters) - 10
4. [`SigVerifyCostED25519`](#auth_MaxMemoCharacters) - 590
5. [`SigVerifyCostSecp256k1`](#auth_MaxMemoCharacters) - 1000

***
## The `bank` Module
The [`bank` module](#bank) is responsible for token transfer functionalities.
1. [`sendenabled`](#bank_sendenabled) - true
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

<a name="gov"/>

## The `staking` Module
The `staking` module is responsible for the proof of stake (PoS) layer of the Stratos-chain. `staking` currently has four parameters that may be modified by governance proposal:
1. [`UnbondingTime`](#1-UnbondingTime) - 1814400000000000 (nanoseconds) = 1814400seconds = 21days
2. [`MaxValidators`](#2-MaxValidators) - 125
3. [`KeyMaxEntries`](#3-KeyMaxEntries) - 7
4. [`BondDenom`](#4-BondDenom) - uatom (micro-STOS)

### 1. `UnbondingTime`
The time duration required for bonded ATOMs to unbond and become transferrable, in nanoseconds.  `Stratos-chain` default: `1814400000000000`

In order to participate as a Cosmos Hub validator or delegator, ATOMs must be bonded (also known as staking). Once bonded, ATOMs are locked by the protocol and are no longer transferrable. When ATOM unbonding is initiated, the `UnbondingTime` of 1814400000000000 nanoseconds (21 days) duration must pass before the ATOMs will be unlocked and transferrable.

ATOMs are used as a bond when staking. A bond may be slashed (ie. partially destroyed) when a validator has been proven to have broken protocol rules. Why? Primarily as a solution to the "[nothing-at-stake](https://medium.com/coinmonks/understanding-proof-of-stake-the-nothing-at-stake-theory-1f0d71bc027)" problem. In the scenario of an accidental or malicious attempt to rewrite history and reverse a transaction, a new chain ("fork") may be created in parallel with the primary chain. Without the risk of losing this bond, the optimal strategy for any validator is to validate blocks on both chains so that the validator gets their reward no matter which fork wins. A bond makes it more likely that the optimal strategy for validators will be to only validate blocks for the true ("canonical") chain.

Why is `UnbondingTime` so long? It can take time to discover that a validator has committed equivocation ie. signed two blocks at the same block height. If a validator commits equivocation and then unbonds before being caught, the protocol can no longer slash (ie. partially destroy) the validator's bond.

#### Notes
The ability to punish a validator for committing equivocation is associated with the strength of the protocol's security guarantees.

### 2. `MaxValidators`
The maximum number of validators that may participate in validating blocks, earning rewards, and governance voting. `Stratos-chain` default: `125`

Validators are ranked by stake-backing based upon the sum of their delegations, and only the top 125 are designated to be active (aka "the active set"). The active set may change any time delegation amounts change. Only active validators may participate in validating blocks, earning rewards, and governance voting. ATOM-holders may participate in staking by delegating their bonded ATOMs to one or more validators in the active set. Delegators may only earn rewards and have their governance votes count if they are delegating to an active validator, the set of which is capped by `MaxValidators`.

#### Notes
Prior to `cosmoshub-3`, the Cosmos Hub had a maximum set of 100 active validators. Text-based governance proposal [Prop10](https://hubble.figment.network/cosmos/chains/cosmoshub-2/governance/proposals/10) signalled agreement that the active set be increased to 125 validators. Block times were ~6.94 seconds/block with 100 validators, and are now ~7.08 seconds/block with 125 validators.

It may be argued that after the Cosmos creators, the validator cohort may be the largest group of contributors to the Cosmos Hub community. Changes to the number of active validator participants may also affect the non-validator contributions to the Cosmos Hub.

### 3. `KeyMaxEntries`
The maximum number of unbondings between a delegator and validator within the [unbonding period](#1-UnbondingTime).
A delegator's maximum number of simultaneous redelegations from one validator to another validator within the [unbonding period](#1-UnbondingTime). `Stratos-chain` default: `7`

Each delegator has a limited number of times that they may unbond ATOM amounts from a unique validator within the [unbonding period](#1-UnbondingTime). Each delegator also has a limited number of times that they may redelegate from one unique validator to another unique validator within the unbonding period. This limit is set by the parameter `KeyMaxEntries`, which is currently `7`. To be clear, this limit does not apply to a delegator that is redelegating from one validator to different validators.

### Notes
Aleksandr (All in Bits; Fission Labs) wrote more about `KeyMaxEntries` [here in this article](https://blog.cosmos.network/re-delegations-in-the-cosmos-hub-7d2f5ea59f56).

### 4. `BondDenom`
The unit and denomination for the asset bonded in the system. `Stratos-chain` default: `uatom`

When using an asset as a bond on the Cosmos Hub, the unit and denomination of the asset is denoted as the `uatom`, or micro-ATOM, where 1 ATOM is considered 1000000uatom. The protocol doesn't use ATOM for bonds, only uatom.



#### Changing the value of `BondDenom`
Changing the `BondDenom` parameter will make any bond transactions with `uatom` fail and will require the new `BondDenom` parameter string in order for bond transactions to be successful. Changing this parameter is likely to have breaking changes for applications that offer staking and delegation functionality.

### Technical Specifications

The `staking` module is responsible for supporting an advanced Proof of Stake (PoS) system. In this system, holders of the native staking token of the chain can become validators and can delegate tokens to validators, ultimately determining the effective validator set for the system.

The `staking` module contains the following parameters:

| Key           | Type   | cosmoshub-3 genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| UnbondingTime     | string (time ns) | "1814400000000000" |
| MaxValidators     | uint16           | 125               |
| KeyMaxEntries     | uint16           | 7                 |
| BondDenom         | string           | "uatom"           |
| HistoricalEntries | uint16           | **not yet applicable**                 |


# Verify Parameter Values
## Genesis (aka launch) Parameters
This is useful if you don't have `gaiacli` installed and don't have a reason to believe that the parameter has changed since the chain launched.

Each parameter may be verified in the chain's genesis file, [found here](https://raw.githubusercontent.com/cosmos/launch/master/genesis.json). These are the parameters that the latest Cosmos Hub chain launched with, and will remain so, unless a governance proposal changes them. I've outlined those original values in the [Technical Specifications section](#technical-specifications).

The genesis file is text-based and large. The genesis parameter naming scheme isn't identical to those listed above, so when I search, I put one underscore between upper and lowercase characters, then convert all characters to lowercase.

For example, if I want to search for `UnbondingTime`, I'll search the [genesis file](https://raw.githubusercontent.com/cosmos/launch/master/genesis.json) for `unbonding_time`.

## Current Parameters
You may verify the current parameter values (in case they were modified via governance proposal post-launch) with the [gaiacli command-line application](/gaiacli). Here are the commands for each:
1. `UnbondingTime` - `gaiacli q ..` --> **to do** <--



***

## The `slashing` Module
The [`slashing` module](#gov) is responsible for enabling the Cosmos Hub to penalize any validator for an attributable violation of protocol rules by slashing (ie. partially destroying) the bonded ATOMs of their stake-backing. Penalties may include a) burning some amount of a staked bond and b) removing the ability to vote on future blocks and governance proposals for a period of time.
1. [`SignedBlocksWindow`](#gov) - 10000 (blocks)
2. [`MinSignedPerWindow`](#gov) - 0.050000000000000000 (proportion)
3. [`DowntimeJailDuration`](#gov)) - 600000000000 (nanoseconds)
4. [`SlashFractionDoubleSign`](#gov) - 0.050000000000000000 (proportion)
5. [`SlashFractionDowntime`](https://github.com/gavinly/CosmosParametersWiki/blob/master/Slashing.md#5-SlashFractionDowntime) - 0.000100000000000000 (proportion)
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