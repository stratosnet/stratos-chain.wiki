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

For each param-change proposal, there are six components:

* [`title`](#title): the distinguishing name of the proposal, typically the way the that explorers list proposals
* [`description`](#description): the body of the proposal that further describes what is being proposed and details surrounding the proposal
* [`subspace`](#subspace): the Stratos-chain Hub module with the parameter that is being changed
* [`key`](#key): the parameter that will be changed
* [`value `](#value ): the value of the parameter that will be changed by the governance mechanism
* [`deposit`](#deposit): the value of the parameter is an array. A simple `deposit` looks like: 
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

## The `gov` Module
The `gov` module is responsible for on-chain governance proposals and voting functionality. `gov` currently has three parameters with six subkeys that may be modified by governance proposal:
1. [`depositparams`](#1-depositparams)
   - [`min_deposit`](#mindeposit) - `512000000` `ustos` (micro-STOSs)
   - [`max_deposit_period`](#maxdepositperiod) - `1209600000000000` (nanoseconds) = 1209600seconds = 14days

2. [`votingparams`](#2-votingparams)
   - [`voting_period`](#votingperiod) - `1209600000000000` (nanoseconds) = 1209600seconds = 14days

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


# Verify Parameter Values
## Genesis (aka launch) Parameters
This is useful if you don't have `gaiacli` installed and don't have a reason to believe that the parameter has changed since the chain launched.

Each parameter may be verified in the chain's genesis file, [found here](https://raw.githubusercontent.com/cosmos/launch/master/genesis.json). These are the parameters that the latest Cosmos Hub chain launched with, and will remain so, unless a governance proposal changes them. I've outlined those original values in the [Technical Specifications section](#technical-specifications).

The genesis file is text-based and large. The genesis parameter naming scheme isn't identical to those listed above, so when I search, I put one underscore between upper and lowercase characters, then convert all characters to lowercase.

For example, if I want to search for `depositparams`, I'll search the [genesis file](https://raw.githubusercontent.com/cosmos/launch/master/genesis.json) for `deposit_params`.

## Current Parameters
You may verify the current parameter values (in case they were modified via governance proposal post-launch) with the [gaiacli command-line application](/gaiacli). Here are the commands for each:
1. `depositparams` - `gaiacli q ..` --> **to do** <--

# Technical Specifications

The `gov` module is responsible for the on-chain governance system. In this system, holders of the native staking token of the chain may vote on proposals on a 1-token per 1-vote basis. Next is a list of features the module currently supports:

- **Proposal submission**: Users can submit proposals with a deposit. Once the minimum deposit is reached, proposal enters voting period
- **Vote**: Participants can vote on proposals that reached MinDeposit
- **Inheritance and penalties**: Delegators inherit their validator's vote if they don't vote themselves.
- **Claiming deposit**: Users that deposited on proposals can recover their deposits if the proposal was accepted OR if the proposal never entered voting period.

The `gov` module contains the following parameters:

| Key           | Type   | cosmoshub-3 genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| depositparams | object | {"min_deposit":[{"denom":"uatom","amount":"512000000"}],"max_deposit_period":"1209600000000000"}     |
| **Subkeys** |
| min_deposit        | array (coins)    | [{"denom":"uatom","amount":"512000000"}] |
| max_deposit_period | string (time ns) | "1209600000000000"                       |

| Key           | Type   | cosmoshub-3 genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| votingparams  | object | {"voting_period":"1209600000000000"}     |
| **Subkey** |
| voting_period      | string (time ns) | "1209600000000000" |

| Key           | Type   | cosmoshub-3 genesis setting                                                                     |
|---------------|--------|:----------------------------------------------------------------------------------------------------|
| depositparams | object | {"min_deposit":[{"denom":"uatom","amount":"512000000"}],"max_deposit_period":"1209600000000000"}     |
| **Subkeys** |
| quorum             | string (dec)     | "0.400000000000000000" |
| threshold          | string (dec)     | "0.500000000000000000"                       |
| veto               | string (dec)     | "0.334000000000000000" |

__NOTE__: The governance module contains parameters that are objects unlike other
modules. If only a subset of parameters are desired to be changed, only they need
to be included and not the entire parameter object structure.

***

## The `staking` Module
The [`staking` module](#gov) is responsible for the proof of stake (PoS) layer of the Cosmos Hub blockchain.
1. [`UnbondingTime`](#gov) - 1814400000000000 (nanoseconds)
2. [`MaxValidators`](#gov) - 125
3. [`KeyMaxEntries`](#gov) - 7
4. [`BondDenom`](#gov) - uatom (micro-ATOM)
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