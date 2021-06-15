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


# Stratos-chain Hub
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
The [`gov` module](#gov) is responsible for on-chain governance proposals and voting functionality.
1. [`depositparams`](#gov)
   - [`mindeposit`](#gov) - `512000000` `uatom` (micro-ATOMs)
   - [`maxdepositperiod`](#gov) - `1209600000000000` (nanoseconds)
2. [`votingparams`](#gov)
   - [`votingperiod`](#gov)) - `1209600000000000` (nanoseconds)
3. [`tallyparams`](#gov)
   - [`quorum`](#gov) - `0.400000000000000000` (proportion of network)
   - [`threshold`](#gov)) - `0.500000000000000000` (proportion of voting power)
   - [`veto`](#gov) - `0.334000000000000000` (proportion of voting power)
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