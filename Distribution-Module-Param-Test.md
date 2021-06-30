# Distribution Module Test

## Overview
The `distribution` module is responsible for distributing staking rewards between validators, delegators, and the Community Pool. `distribution` parameter test consists of the following sections

1. [`default params`](#default-params) - 0.020000000000000000 (default proportion)
2. [`community_tax`](#community_tax) - 0.020000000000000000 (default proportion)
3. [`base_proposer_reward`](#base_proposer_reward) - 0.010000000000000000 (default proportion)
4. [`bonus_proposer_reward`](#bonus_proposer_reward) - 0.040000000000000000 (default proportion)
5. [`withdraw_addr_enabled`](#withdraw_addr_enabled) - default as true
6. [`summary`](#Summary)


### Commands

```
./build/stchaincli tx gov submit-proposal param-change ./build/helpers/param_change.json --from=st1hpkwcqd2gcpxcfw3lt3rga0epedh9xyqral48q --home=build/node/stchaincli --chain-id=test-chain --keyring-backend=test --broadcast-mode=sync

./build/stchaincli tx gov deposit 1 100000000ustos --from st1hpkwcqd2gcpxcfw3lt3rga0epedh9xyqral48q --home=build/node/stchaincli --chain-id=test-chain --keyring-backend=test --broadcast-mode=sync

./build/stchaincli tx gov vote 1 yes --from st1hpkwcqd2gcpxcfw3lt3rga0epedh9xyqral48q  --home=build/node/stchaincli --chain-id=test-chain --keyring-backend=test --broadcast-mode=sync

```
The `param_change.json` will be showed in detail in each testing section.


## default-params

All Txs are valid 

```json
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



### Query

```
./build/stchaincli query gov proposals --home=build/node/stchaincli --chain-id=test-chain
- content:
  title: Param-Change All distribution Params
  description: This is a test to update all param-changes together in distribution Module
  changes:
    - subspace: distribution
      key: communitytax
      value: '"0.020000000000000000"'
    - subspace: distribution
      key: baseproposerreward
      value: '"0.010000000000000000"'
    - subspace: distribution
      key: bonusproposerreward
      value: '"0.040000000000000000"'
    - subspace: distribution
      key: withdrawaddrenabled
      value: "true"
      id: 1
      proposal_status: 3
      final_tally_result:
      "yes": "500000000000"
      abstain: "0"
      "no": "0"
      no_with_veto: "0"
      submit_time: 2021-06-29T16:28:21.417895016Z
      deposit_end_time: 2021-06-29T16:30:01.417895016Z
      total_deposit:
    - denom: ustos
      amount: "100010000"
      voting_start_time: 2021-06-29T16:28:56.696588161Z
      voting_end_time: 2021-06-29T16:30:36.696588161Z

```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chain
community_tax: "0.020000000000000000"
base_proposer_reward: "0.010000000000000000"
bonus_proposer_reward: "0.040000000000000000"
withdraw_addr_enabled: true
```


## community_tax 

`communitytax` determines the proportion of staking rewards diverted to the community pool. Its value should be  `0 <= communitytax < 1` by testing

Decreasing the value of the `communitytax` parameter will decrease the rate that the community pool is funded and will 
increase the staking rewards captured by staking participants. This will make it more likely for the community pool 
to be exhausted and could potentially increase the motivation for participants to stake.

Increasing the value of the `communitytax` parameter will increase the rate that the community pool is funded and will 
decrease the staking rewards captured by staking participants. This will make it more less for the community pool 
to be exhausted and could potentially decrease the motivation for participants to stake.

### communitytax=0

All Txs are valid

```json
{
  "title": "Param-Change Distribution communitytax = 0",
  "description": "This is a test to update communitytax to 0 in distribution Module",
  "changes": [
    {
      "subspace": "distribution",
      "key": "communitytax",
      "value": "0.000000000000000000"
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

Query:

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query gov proposals --home=build/node/stchaincli --chain-id=test-chain
- content:
    title: Param-Change Distribution communitytax = 0
    description: This is a test to update communitytax to 0 in distribution Module
    changes:
    - subspace: distribution
      key: communitytax
      value: '"0.000000000000000000"'
  id: 1
  proposal_status: 3
  final_tally_result:
    "yes": "500000000000"
    abstain: "0"
    "no": "0"
    no_with_veto: "0"
  submit_time: 2021-06-29T17:22:09.955517431Z
  deposit_end_time: 2021-06-29T17:23:49.955517431Z
  total_deposit:
  - denom: ustos
    amount: "100010000"
  voting_start_time: 2021-06-29T17:22:20.006468717Z
  voting_end_time: 2021-06-29T17:24:00.006468717Z

```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chain
community_tax: "0.000000000000000000"
base_proposer_reward: "0.010000000000000000"
bonus_proposer_reward: "0.040000000000000000"
withdraw_addr_enabled: true

```

### community_tax=0.999...

All Txs are valid

```json
{
  "title": "Param-Change communitytax = 0.999...",
  "description": "This is a test to update communitytax=0.999... in distribution Module",
  "changes": [
    {
      "subspace": "distribution",
      "key": "communitytax",
      "value": "0.999999999999999999"
    },

    {
      "subspace": "distribution",
      "key": "baseproposerreward",
      "value": "0.000000000000000000"
    },

    {
      "subspace": "distribution",
      "key": "bonusproposerreward",
      "value": "0.000000000000000000"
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

Query

```
- content:    title: Param-Change communitytax = 0.999...    description: This is a test to update communitytax=0.999... in distribution Module    changes:    - subspace: distribution      key: communitytax      value: '"0.999999999999999999"'    - subspace: distribution      key: baseproposerreward      value: '"0.000000000000000000"'    - subspace: distribution      key: bonusproposerreward      value: '"0.000000000000000000"'    - subspace: distribution      key: withdrawaddrenabled      value: "true"  id: 2  proposal_status: 3  final_tally_result:    "yes": "500000000000"    abstain: "0"    "no": "0"    no_with_veto: "0"  submit_time: 2021-06-30T01:53:58.546715264Z  deposit_end_time: 2021-06-30T01:55:38.546715264Z  total_deposit:  - denom: ustos    amount: "100010000"  voting_start_time: 2021-06-30T01:54:23.742895833Z  voting_end_time: 2021-06-30T01:56:03.742895833Z
```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chaincommunity_tax: "0.999999999999999999"base_proposer_reward: "0.000000000000000000"bonus_proposer_reward: "0.000000000000000000"withdraw_addr_enabled: true
```

### communitytax=1

All Txs are valid

```json
{  "title": "Param-Change Distribution communitytax = 1",  "description": "This is a test to update communitytax to 1 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "communitytax",      "value": "1.000000000000000000"    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Error when the proposal vote_period ends:

```
E[2021-06-29|13:08:40.834] CONSENSUS FAILURE!!!                         module=consensus err="negative coin amount" stack="goroutine 69 [running]:\nruntime/debug.Stack(0xc003897cb0, 0x1256960, 0x1726240)\n\t/usr/local/go/src/runtime/debug/stack.go:24 +0x9f\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2(0xc000eae700, 0x15e65b8)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:629 +0x57\npanic(0x1256960, 0x1726240)\n\t/usr/local/go/src/runtime/panic.go:969 +0x1b9\ngithub.com/cosmos/cosmos-sdk/types.DecCoins.Sub(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/dec_coin.go:307\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokensToValidator(0x175e5e0, 0xc00101f650, 0xc000e64690, 0xc000e64690, 0x175e5e0, 0xc00101f620, 0x175e620, 0xc00101f6c0, 0xc0002c14e0, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:106 +0xeeb\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokens(0x175e5e0, 0xc00101f650, 0xc000e64690, 0xc000e64690, 0x175e5e0, 0xc00101f620, 0x175e620, 0xc00101f6c0, 0xc0002c14e0, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:93 +0x1273\ngithub.com/cosmos/cosmos-sdk/x/distribution.BeginBlocker(0x176ff80, 0xc0000ca030, 0x1780020, 0xc003803940, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/abci.go:26 +0x32c\ngithub.com/cosmos/cosmos-sdk/x/distribution.AppModule.BeginBlock(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/module.go:147\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(0xc000e64e00, 0x176ff80, 0xc0000ca030, 0x1780020, 0xc003803940, 0xa, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/module/module.go:297 +0x1d8\ngithub.com/stratosnet/stratos-chain/app.(*NewApp).BeginBlocker(...)\n\t/mnt/hgfs/code/multinode_dev/stratos-chain/app/app.go:340\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(0xc000e9d680, 0xc0002fb2e0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/baseapp/abci.go:136 +0x4a2\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(0xc00100ee40, 0xc0002fb2e0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/abci/client/local_client.go:231 +0xf8\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(0xc0000515c0, 0xc0002fb2e0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/proxy/app_conn.go:69 +0x75\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp(0x1770980, 0xc00101cbc0, 0x177a780, 0xc0000515c0, 0xc000022a80, 0x1781b20, 0xc0000cefa8, 0x6, 0xc001015380, 0xa)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:284 +0x45d\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(0xc0002b7810, 0xa, 0x0, 0xc001015370, 0x6, 0xc001015380, 0xa, 0x111, 0xc000045ca0, 0x20, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:135 +0x194\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc000eae700, 0x112)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1470 +0x9e8\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc000eae700, 0x112)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1388 +0x428\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1(0xc000eae700, 0x0, 0x112)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1323 +0x90\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc000eae700, 0x112, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1360 +0x656\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc000eae700, 0xc00353a780, 0x0, 0x0, 0xc00389fb48, 0x49787b, 0xc0000bf1a0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1908 +0xb25\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc000eae700, 0xc00353a780, 0x0, 0x0, 0xc00389fb90, 0x5036ad, 0x145bae2)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1725 +0x53\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc000eae700, 0x174d020, 0xc00323a218, 0x0, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:725 +0x545\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc000eae700, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:676 +0x5ca\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:347 +0x165\n"
```

## base_proposer_reward

The fixed base reward bonus for the validator proposing a block, as a proportion of transaction fees. Its value should be  `0 <= baseproposerreward < 1` by testing

Decreasing the value of the `baseproposerreward` parameter will decrease the advantage that the proposer has over other validators. 
This may decrease an operator's motivation to ensure that its validator is reliably online and includes at least 2/3 precommit signatures 
of the other validators in its proposed block.


Increasing the value of the `baseproposerreward` parameter will increase the advantage that the proposer has over other validators. 
This may increase an operator's motivation to ensure that its validator is reliably online and includes at least 2/3 precommit signatures 
of the other validators in its proposed block.

Notes

The Cosmos Hub transaction fee volume is proportionally very low in value compared to the inflationary block rewards, 
and until that changes, this parameter will likely have very little impact on validator behaviors. 
As fee volumes increase, the `baseproposerreward` bonus may incentivize delegations to the validator(s) 
with the greatest stake-backing.

### base_proposer_reward=0

All Txs are valid

```json
{  "title": "Param-Change Distribution base_proposer_reward = 0",  "description": "This is a test to update base_proposer_reward to 0 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "0.000000000000000000"    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Query

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chaincommunity_tax: "0.000000000000000000"base_proposer_reward: "0.000000000000000000"bonus_proposer_reward: "0.040000000000000000"withdraw_addr_enabled: true
```


### base_proposer_reward=0.999...

All Txs are valid

```json
{  "title": "Param-Change baseproposerreward = 0.999...",  "description": "This is a test to update baseproposerreward=0.999... in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "communitytax",      "value": "0.000000000000000000"    },    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "0.999999999999999999"    },    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "0.000000000000000000"    },    {      "subspace": "distribution",      "key": "withdrawaddrenabled",      "value": true    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Query

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query gov proposals --home=build/node/stchaincli --chain-id=test-chain- content:    title: Param-Change baseproposerreward = 0.999...    description: This is a test to update baseproposerreward=0.999... in distribution Module    changes:    - subspace: distribution      key: communitytax      value: '"0.000000000000000000"'    - subspace: distribution      key: baseproposerreward      value: '"0.999999999999999999"'    - subspace: distribution      key: bonusproposerreward      value: '"0.000000000000000000"'    - subspace: distribution      key: withdrawaddrenabled      value: "true"  id: 1  proposal_status: 3  final_tally_result:    "yes": "500000000000"    abstain: "0"    "no": "0"    no_with_veto: "0"  submit_time: 2021-06-30T01:49:06.918537309Z  deposit_end_time: 2021-06-30T01:50:46.918537309Z  total_deposit:  - denom: ustos    amount: "100010000"  voting_start_time: 2021-06-30T01:49:16.975861088Z  voting_end_time: 2021-06-30T01:50:56.975861088Z
```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chaincommunity_tax: "0.000000000000000000"base_proposer_reward: "0.999999999999999999"bonus_proposer_reward: "0.000000000000000000"withdraw_addr_enabled: true
```

### base_proposer_reward=1

All Txs are valid

```json
{  "title": "Param-Change Distribution base_proposer_reward = 1",  "description": "This is a test to update base_proposer_reward to 1 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "1.000000000000000000"    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Error when the proposal vote_period ends:

```
E[2021-06-29|14:06:27.218] CONSENSUS FAILURE!!!                         module=consensus err="negative coin amount" stack="goroutine 66 [running]:\nruntime/debug.Stack(0xc003b187f8, 0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/debug/stack.go:24 +0x9f\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2(0xc0002a8380, 0x15e65b8)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:629 +0x57\npanic(0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/panic.go:969 +0x1b9\ngithub.com/cosmos/cosmos-sdk/types.DecCoins.Sub(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/dec_coin.go:307\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokens(0x175e5e0, 0xc000fef600, 0xc0004a80e0, 0xc0004a80e0, 0x175e5e0, 0xc000fef5d0, 0x175e620, 0xc000fef670, 0xc000eae700, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:66 +0x167a\ngithub.com/cosmos/cosmos-sdk/x/distribution.BeginBlocker(0x176ff80, 0xc0000400a8, 0x1780020, 0xc001fa8f80, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/abci.go:26 +0x32c\ngithub.com/cosmos/cosmos-sdk/x/distribution.AppModule.BeginBlock(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/module.go:147\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(0xc0004a8930, 0x176ff80, 0xc0000400a8, 0x1780020, 0xc001fa8f80, 0xa, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/module/module.go:297 +0x1d8\ngithub.com/stratosnet/stratos-chain/app.(*NewApp).BeginBlocker(...)\n\t/mnt/hgfs/code/multinode_dev/stratos-chain/app/app.go:340\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(0xc000e6fe00, 0xc001f70f00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/baseapp/abci.go:136 +0x4a2\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(0xc000fb6960, 0xc001f70f00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/abci/client/local_client.go:231 +0xf8\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(0xc000203980, 0xc001f70f00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/proxy/app_conn.go:69 +0x75\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp(0x1770980, 0xc000fd4600, 0x177a780, 0xc000203980, 0xc003ae0540, 0x1781b20, 0xc0000101a0, 0x6, 0xc000eb0790, 0xa)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:284 +0x45d\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(0xc00002f0a0, 0xa, 0x0, 0xc000eb0780, 0x6, 0xc000eb0790, 0xa, 0x108, 0xc001078b80, 0x20, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:135 +0x194\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc0002a8380, 0x109)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1470 +0x9e8\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc0002a8380, 0x109)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1388 +0x428\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1(0xc0002a8380, 0x0, 0x109)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1323 +0x90\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc0002a8380, 0x109, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1360 +0x656\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc0002a8380, 0xc000171ae0, 0x0, 0x0, 0xc003b1fb48, 0x49787b, 0xc0000ac710)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1908 +0xb25\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc0002a8380, 0xc000171ae0, 0x0, 0x0, 0xc003b1fb90, 0x5036ad, 0x145bae2)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1725 +0x53\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc0002a8380, 0x174d020, 0xc0037265f8, 0x0, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:725 +0x545\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc0002a8380, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:676 +0x5ca\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:347 +0x165\n"
```

## bonus_proposer_reward

The maximum additional reward bonus for the validator proposing a block, as a proportion of transaction fees. Its value should be  `0 <= bonusproposerreward < 1` by testing

Decreasing the value of the `bonusproposerreward` parameter will decrease the advantage that the proposer has over other validators. 
This may decrease an operator's motivation to ensure that its validator is reliably online and includes more than 2/3 precommit 
signatures from the other validators in its proposed block.


Increasing the value of the `bonusproposerreward` parameter will increase the advantage that the proposer has over other validators. 
This may increase an operator's motivation to ensure that its validator is reliably online and includes more than 2/3 precommit 
signatures from the other validators in its proposed block.


Notes

The Cosmos Hub transaction fee volume is proportionally very low in value compared to the inflationary block rewards, 
and until that changes, this parameter will likely have very little impact on validator behaviors. 
As fee volumes increase, the `bonusproposerreward` bonus may incentivize delegations to the validator(s) with the 
greatest stake-backing. 

### Example

In this example, there are 10 validators with equal stake. Each of them applies a 1% commission rate and has 20% of self-delegated STOSs. Now comes a successful block that collects a total of 1025.51020408 STOSs in fees.

First, a 2% tax is applied. The corresponding STOSs go to the community pool. Community pool's funds can be allocated through governance to fund bounties and upgrades.

2% * 1025.51020408 = 20.51020408 STOSs go to the community pool
1005 STOSs now remain. Let's assume that the proposer included 100% of the signatures in its block. It thus obtains the full bonus of 5%.

We have to solve this simple equation to find the reward R for each validator:

9*R + R + R*5% = 1005 ⇔ R = 1005/10.05 = 100

For the proposer validator:

The pool obtains R + R * 5%: 105 STOSs

Commission: 105 * 80% * 1% = 0.84 STOSs

Validator's reward: 105 * 20% + Commission = 21.84 STOSs

Delegators' rewards: 105 * 80% - Commission = 83.16 STOSs (each delegator will be able to claim its portion of these rewards in proportion to their stake)

For each non-proposer validator:

The pool obtains R: 100 STOSs

Commission: 100 * 80% * 1% = 0.8 StOSs

Validator's reward: 100 * 20% + Commission = 20.8 STOSs

Delegators' rewards: 100 * 80% - Commission = 79.2 STOSs (each delegator will be able to claim their portion of these rewards in proportion to their stake)

### bonus_proposer_reward=0

All Txs are valid

```json
{  "title": "Param-Change Distribution bonus_proposer_reward = 0",  "description": "This is a test to update bonus_proposer_reward to 0 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "0.000000000000000000"    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Query

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query gov proposals --home=build/node/stchaincli --chain-id=test-chain- content:    title: Param-Change Distribution bonus_proposer_reward = 0    description: This is a test to update bonus_proposer_reward to 0 in distribution Module    changes:    - subspace: distribution      key: bonusproposerreward      value: '"0.000000000000000000"'  id: 1  proposal_status: 3  final_tally_result:    "yes": "500000000000"    abstain: "0"    "no": "0"    no_with_veto: "0"  submit_time: 2021-06-29T20:11:06.963514136Z  deposit_end_time: 2021-06-29T20:12:46.963514136Z  total_deposit:  - denom: ustos    amount: "100010000"  voting_start_time: 2021-06-29T20:11:22.061884282Z  voting_end_time: 2021-06-29T20:13:02.061884282Z
```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chaincommunity_tax: "0.020000000000000000"base_proposer_reward: "0.010000000000000000"bonus_proposer_reward: "0.000000000000000000"withdraw_addr_enabled: true
```


### bonus_proposer_reward=0.999...

All Txs are valid

```json
{  "title": "Param-Change bonusproposerreward = 0.999...",  "description": "This is a test to update bonusproposerreward=0.999... in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "communitytax",      "value": "0.000000000000000000"    },    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "0.000000000000000000"    },    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "0.999999999999999999"    },    {      "subspace": "distribution",      "key": "withdrawaddrenabled",      "value": true    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Query

```
- content:    title: Param-Change bonusproposerreward = 0.999...    description: This is a test to update bonusproposerreward=0.999... in distribution Module    changes:    - subspace: distribution      key: communitytax      value: '"0.000000000000000000"'    - subspace: distribution      key: baseproposerreward      value: '"0.000000000000000000"'    - subspace: distribution      key: bonusproposerreward      value: '"0.999999999999999999"'    - subspace: distribution      key: withdrawaddrenabled      value: "true"  id: 3  proposal_status: 3  final_tally_result:    "yes": "500000000000"    abstain: "0"    "no": "0"    no_with_veto: "0"  submit_time: 2021-06-30T02:04:52.608429725Z  deposit_end_time: 2021-06-30T02:06:32.608429725Z  total_deposit:  - denom: ustos    amount: "100010000"  voting_start_time: 2021-06-30T02:05:07.701707336Z  voting_end_time: 2021-06-30T02:06:47.701707336Z
```

```
/mnt/hgfs/code/multinode_dev/stratos-chain$ ./build/stchaincli query distribution params --home=build/node/stchaincli --chain-id=test-chaincommunity_tax: "0.000000000000000000"base_proposer_reward: "0.000000000000000000"bonus_proposer_reward: "0.999999999999999999"withdraw_addr_enabled: true
```

### base_proposer_reward=1

All Txs are valid

```json
{  "title": "Param-Change Distribution bonus_proposer_reward = 1",  "description": "This is a test to update bonus_proposer_reward to 1 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "1.000000000000000000"    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Error when the proposal vote_period ends:

```
E[2021-06-29|16:17:39.588] CONSENSUS FAILURE!!!                         module=consensus err="negative coin amount" stack="goroutine 78 [running]:\nruntime/debug.Stack(0xc0033187f8, 0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/debug/stack.go:24 +0x9f\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2(0xc000e4b180, 0x15e65b8)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:629 +0x57\npanic(0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/panic.go:969 +0x1b9\ngithub.com/cosmos/cosmos-sdk/types.DecCoins.Sub(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/dec_coin.go:307\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokens(0x175e5e0, 0xc000fd14e0, 0xc00025c000, 0xc00025c000, 0x175e5e0, 0xc000fd14b0, 0x175e620, 0xc000fd1550, 0xc000fa5720, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:66 +0x167a\ngithub.com/cosmos/cosmos-sdk/x/distribution.BeginBlocker(0x176ff80, 0xc0000ca030, 0x1780020, 0xc0031951c0, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/abci.go:26 +0x32c\ngithub.com/cosmos/cosmos-sdk/x/distribution.AppModule.BeginBlock(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/module.go:147\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(0xc00025d3b0, 0x176ff80, 0xc0000ca030, 0x1780020, 0xc0031951c0, 0xa, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/module/module.go:297 +0x1d8\ngithub.com/stratosnet/stratos-chain/app.(*NewApp).BeginBlocker(...)\n\t/mnt/hgfs/code/multinode_dev/stratos-chain/app/app.go:340\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(0xc000fc9040, 0xc002a01e00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/baseapp/abci.go:136 +0x4a2\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(0xc00048d140, 0xc002a01e00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/abci/client/local_client.go:231 +0xf8\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(0xc000051880, 0xc002a01e00, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/proxy/app_conn.go:69 +0x75\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp(0x1770980, 0xc0004b9860, 0x177a780, 0xc000051880, 0xc000cb7500, 0x1781b20, 0xc000010e68, 0x6, 0xc000def740, 0xa)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:284 +0x45d\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(0xc000031b90, 0xa, 0x0, 0xc000def730, 0x6, 0xc000def740, 0xa, 0x53, 0xc002fd9f40, 0x20, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:135 +0x194\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc000e4b180, 0x54)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1470 +0x9e8\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc000e4b180, 0x54)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1388 +0x428\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1(0xc000e4b180, 0x0, 0x54)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1323 +0x90\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc000e4b180, 0x54, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1360 +0x656\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc000e4b180, 0xc002ce0140, 0x0, 0x0, 0xc00331fb48, 0x49787b, 0xc0000bc7e0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1908 +0xb25\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc000e4b180, 0xc002ce0140, 0x0, 0x0, 0xc00331fb90, 0x5036ad, 0x145bae2)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1725 +0x53\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc000e4b180, 0x174d020, 0xc002973680, 0x0, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:725 +0x545\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc000e4b180, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:676 +0x5ca\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:347 +0x165\n"
```

## withdraw_addr_enabled

Determines whether or not delegators may set a separate address for receiving staking rewards.
default: `true`
Delegators can designate a separate withdrawal address (account) that receives staking rewards
when `withdrawaddrenabled` is set to `true`. 
When `withdrawaddrenabled` is set to `false`, 
the delegator can no longer designate a separate address for withdrawals.

Changing the `withdrawaddrenabled` to false will prevent delegators from changing or 
setting a separate withdrawal address (account) that receives the staking rewards. 


## Exceptions

From the above discussions, we know that it is not allowed for `communitytax`, `baseproposerreward` 
and `bonusproposerreward` to be a value greater than 1.0 respectively. What about
if the sum value of the `communitytax`, `baseproposerreward`, and `bonusproposerreward` 
parameters is greater than 1.00? It also apparently cause the chain to panic and halt.

Suppose, we have the parameter values:

```
community_tax: "0.020000000000000000"base_proposer_reward: "0.999000000000000000"bonus_proposer_reward: "0.040000000000000000"
```

All Txs are valid

```json
{  "title": "Param-Change Sum of Distribution Params Values > 1",  "description": "This is a test to update Sum of Distribution Params Values > 1 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "communitytax",      "value": "0.020000000000000000"    },    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "0.999000000000000000"    },    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "0.040000000000000000"    },    {      "subspace": "distribution",      "key": "withdrawaddrenabled",      "value": true    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Error when the proposal vote_period ends:

```
E[2021-06-29|17:13:03.806] CONSENSUS FAILURE!!!                         module=consensus err="negative coin amount" stack="goroutine 82 [running]:\nruntime/debug.Stack(0xc000e327f8, 0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/debug/stack.go:24 +0x9f\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2(0xc0001fb500, 0x15e65b8)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:629 +0x57\npanic(0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/panic.go:969 +0x1b9\ngithub.com/cosmos/cosmos-sdk/types.DecCoins.Sub(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/dec_coin.go:307\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokens(0x175e5e0, 0xc000f3b990, 0xc000024d90, 0xc000024d90, 0x175e5e0, 0xc000f3b960, 0x175e620, 0xc000f3ba00, 0xc000f6b240, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:66 +0x167a\ngithub.com/cosmos/cosmos-sdk/x/distribution.BeginBlocker(0x176ff80, 0xc0000400a8, 0x1780020, 0xc000c9d680, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/abci.go:26 +0x32c\ngithub.com/cosmos/cosmos-sdk/x/distribution.AppModule.BeginBlock(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/module.go:147\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(0xc000025490, 0x176ff80, 0xc0000400a8, 0x1780020, 0xc000c9d680, 0xa, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/module/module.go:297 +0x1d8\ngithub.com/stratosnet/stratos-chain/app.(*NewApp).BeginBlocker(...)\n\t/mnt/hgfs/code/multinode_dev/stratos-chain/app/app.go:340\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(0xc000f78140, 0xc0026621c0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/baseapp/abci.go:136 +0x4a2\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(0xc0013a5c20, 0xc0026621c0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/abci/client/local_client.go:231 +0xf8\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(0xc0013ad5d0, 0xc0026621c0, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/proxy/app_conn.go:69 +0x75\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp(0x1770980, 0xc00058a440, 0x177a780, 0xc0013ad5d0, 0xc0001eba40, 0x1781b20, 0xc000010c18, 0x6, 0xc000dec860, 0xa)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:284 +0x45d\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(0xc00024a380, 0xa, 0x0, 0xc000dec850, 0x6, 0xc000dec860, 0xa, 0x1b, 0xc000e60920, 0x20, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:135 +0x194\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc0001fb500, 0x1c)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1470 +0x9e8\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc0001fb500, 0x1c)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1388 +0x428\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1(0xc0001fb500, 0x0, 0x1c)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1323 +0x90\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc0001fb500, 0x1c, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1360 +0x656\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc0001fb500, 0xc000cc1680, 0x0, 0x0, 0xc000e39b48, 0x49787b, 0xc0000ac640)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1908 +0xb25\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc0001fb500, 0xc000cc1680, 0x0, 0x0, 0xc000e39b90, 0x5036ad, 0x145bae2)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1725 +0x53\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc0001fb500, 0x174d020, 0xc002e0a510, 0x0, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:725 +0x545\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc0001fb500, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:676 +0x5ca\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:347 +0x165\n"
```


```json
{  "title": "Param-Change Sum of Distribution Params Values = 1",  "description": "This is a test to update Sum of Distribution Params Values = 1 in distribution Module",  "changes": [    {      "subspace": "distribution",      "key": "communitytax",      "value": "0.020000000000000000"    },    {      "subspace": "distribution",      "key": "baseproposerreward",      "value": "0.994000000000000000"    },    {      "subspace": "distribution",      "key": "bonusproposerreward",      "value": "0.040000000000000000"    },    {      "subspace": "distribution",      "key": "withdrawaddrenabled",      "value": true    }  ],  "deposit": [    {      "denom": "ustos",      "amount": "10000"    }  ]}
```

Error when the proposal vote_period ends:

```
E[2021-06-29|22:11:55.295] CONSENSUS FAILURE!!!                         module=consensus err="negative coin amount" stack="goroutine 14 [running]:\nruntime/debug.Stack(0xc0034987f8, 0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/debug/stack.go:24 +0x9f\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine.func2(0xc000297180, 0x15e65b8)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:629 +0x57\npanic(0x1256960, 0x17261a0)\n\t/usr/local/go/src/runtime/panic.go:969 +0x1b9\ngithub.com/cosmos/cosmos-sdk/types.DecCoins.Sub(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/dec_coin.go:307\ngithub.com/cosmos/cosmos-sdk/x/distribution/keeper.Keeper.AllocateTokens(0x175e5e0, 0xc000fc9440, 0xc0002f4070, 0xc0002f4070, 0x175e5e0, 0xc000fc9410, 0x175e620, 0xc000fc94c0, 0xc000f73680, 0xc, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/keeper/allocation.go:66 +0x167a\ngithub.com/cosmos/cosmos-sdk/x/distribution.BeginBlocker(0x176ff80, 0xc0000400a8, 0x1780020, 0xc0027a1e00, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/abci.go:26 +0x32c\ngithub.com/cosmos/cosmos-sdk/x/distribution.AppModule.BeginBlock(...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/x/distribution/module.go:147\ngithub.com/cosmos/cosmos-sdk/types/module.(*Manager).BeginBlock(0xc0002f48c0, 0x176ff80, 0xc0000400a8, 0x1780020, 0xc0027a1e00, 0xa, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/types/module/module.go:297 +0x1d8\ngithub.com/stratosnet/stratos-chain/app.(*NewApp).BeginBlocker(...)\n\t/mnt/hgfs/code/multinode_dev/stratos-chain/app/app.go:340\ngithub.com/cosmos/cosmos-sdk/baseapp.(*BaseApp).BeginBlock(0xc000e49e00, 0xc002b41a40, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/cosmos/cosmos-sdk@v0.39.2/baseapp/abci.go:136 +0x4a2\ngithub.com/tendermint/tendermint/abci/client.(*localClient).BeginBlockSync(0xc000097aa0, 0xc002b41a40, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/abci/client/local_client.go:231 +0xf8\ngithub.com/tendermint/tendermint/proxy.(*appConnConsensus).BeginBlockSync(0xc0000a99e0, 0xc002b41a40, 0x20, 0x20, 0xa, 0x0, 0x0, 0x0, 0x0, 0x0, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/proxy/app_conn.go:69 +0x75\ngithub.com/tendermint/tendermint/state.execBlockOnProxyApp(0x1770980, 0xc000c2d800, 0x177a780, 0xc0000a99e0, 0xc000d33c00, 0x1781b20, 0xc0000b0d88, 0x6, 0xc000e25960, 0xa)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:284 +0x45d\ngithub.com/tendermint/tendermint/state.(*BlockExecutor).ApplyBlock(0xc0000dd880, 0xa, 0x0, 0xc000e25950, 0x6, 0xc000e25960, 0xa, 0x112, 0xc002e110c0, 0x20, ...)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/state/execution.go:135 +0x194\ngithub.com/tendermint/tendermint/consensus.(*State).finalizeCommit(0xc000297180, 0x113)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1470 +0x9e8\ngithub.com/tendermint/tendermint/consensus.(*State).tryFinalizeCommit(0xc000297180, 0x113)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1388 +0x428\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit.func1(0xc000297180, 0x0, 0x113)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1323 +0x90\ngithub.com/tendermint/tendermint/consensus.(*State).enterCommit(0xc000297180, 0x113, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1360 +0x656\ngithub.com/tendermint/tendermint/consensus.(*State).addVote(0xc000297180, 0xc000fe15e0, 0x0, 0x0, 0xc00349fb48, 0x49787b, 0xc00010e570)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1908 +0xb25\ngithub.com/tendermint/tendermint/consensus.(*State).tryAddVote(0xc000297180, 0xc000fe15e0, 0x0, 0x0, 0xc00349fb90, 0x5036ad, 0x145bae2)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:1725 +0x53\ngithub.com/tendermint/tendermint/consensus.(*State).handleMsg(0xc000297180, 0x174d020, 0xc0000b15a8, 0x0, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:725 +0x545\ngithub.com/tendermint/tendermint/consensus.(*State).receiveRoutine(0xc000297180, 0x0)\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:676 +0x5ca\ncreated by github.com/tendermint/tendermint/consensus.(*State).OnStart\n\t/home/hong/go/pkg/mod/github.com/tendermint/tendermint@v0.33.9/consensus/state.go:347 +0x165\n"
```

## Summary

The `distribution` module contains the following parameters

| Key                 | Type         | Stratos-chain genesis setting | conditions                                                   |
| ------------------- | ------------ | ----------------------------- | ------------------------------------------------------------ |
| communitytax        | string (dec) | "0.020000000000000000"        | 0 <= communitytax <1                                         |
| baseproposerreward  | string (dec) | "0.010000000000000000"        | 0 <= baseproposerreward <1                                   |
| bonusproposerreward | string (dec) | "0.040000000000000000"        | 0 <= bonusproposerreward <1                                  |
| withdrawaddrenabled | bool         | true                          | 0 <= communitytax +  baseproposerreward + bonusproposerreward <1 |