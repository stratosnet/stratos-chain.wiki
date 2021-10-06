
## Stratos Chain REST APIs
A REST interface to communicate with Stratos-chain for state queries and transaction operations.

***

## Overview
Generally, all the APIs provided here could be grouped into HTTP `GET` and `POST` requests.
We classified these APIs into sections based on their modules or their operations for an in-depth analysis.

#### `GET` Request
The response content type is `application/json`

#### `POST` Request
The response content type is `application/json`. If it has a request body, the request content is also in `application/json` format.

A `POST` request  will return an **unsigned** transaction, which equals to its equivalent `stchaincli` command with a `--generate-only` flag.

<details>
    <summary>Comparison between REST API and its equivalent <code>stchaincli`</code> command</summary>

Suppose a `send` transaction that transfers tokens from one account to another.
The following comparison demonstrates we can get the same response in both methods.

#### REST API
Http `POST` request
```http request
http://127.0.0.1:1317/bank/accounts/st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6/transfers
```
Request body
```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Send Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "amount": [
    {
      "denom": "ustos",
      "amount": "1000000"
    }
  ]
}
```
Response
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgSend",
                "value": {
                    "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
                    "amount": [
                        {
                            "denom": "ustos",
                            "amount": "1000000"
                        }
                    ]
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Send Tx Example"
    }
}
```

#### `stchaincli` command.
```shell
root@ubuntu:/stratos-chain$ ./build/stchaincli tx send st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6 1000000ustos --fees 100ustos --home=./build/node/stchaincli --chain-id=test-chain --keyring-backend=test --memo "Send Tx Example" --generate-only
```
Output
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgSend",
                "value": {
                    "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
                    "amount": [
                        {
                            "denom": "ustos",
                            "amount": "1000000"
                        }
                    ]
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Send Tx Example"
    }
}
```

</details>

<br>

***

## Auth
`auth` module APIs

<details>
    <summary><code>GET /auth/accounts/{address}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the account information on blockchain</summary>


Request Example:

```http request
http://127.0.0.1:1317/auth/accounts/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s
```

Response Example:

```json
{
  "height": "2536",
  "result": {
    "type": "cosmos-sdk/Account",
    "value": {
      "address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
      "coins": [
        {
          "denom": "ustos",
          "amount": "999500000000000"
        }
      ],
      "public_key": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A4oRGeSYDImfg5OhXPPOQ1p0Sepc5PkxhCV3sDe5uNao"
      },
      "account_number": "0",
      "sequence": "1"
    }
  }
}
```
</details>

<br>

***

## Bank
`bank` module APIs
<details>
    <summary><code>GET /bank/balances/{address}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the account balances</summary>

Request Example:
```http request
http://127.0.0.1:1317/bank/balances/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s
```

Response Example:
```json
{
  "height": "614",
  "result": [
    {
      "denom": "ustos",
      "amount": "999500000000000"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>POST /bank/accounts/{address}/transfers</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Send coins from one account to another</summary>

Request Example:
```http request
http://127.0.0.1:1317/bank/accounts/st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6/transfers
```

Request Body

```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Send Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "amount": [
    {
      "denom": "ustos",
      "amount": "1000000"
    }
  ]
}
```

Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgSend",
        "value": {
          "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
          "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
          "amount": [
            {
              "denom": "ustos",
              "amount": "1000000"
            }
          ]
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Send Tx Example"
  }
}
```

</details>

<br>

***

## Distribution

`distribution` module APIs

<details>
    <summary><code>GET /distribution/delegators/{delegatorAddr}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the total rewards balance from all delegations</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/rewards
```

Response Example:
```json
{
  "height": "2267",
  "result": {
    "rewards": [
      {
        "validator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
        "reward": [
          {
            "denom": "ustos",
            "amount": "41192446491.504000000000000000"
          }
        ]
      }
    ],
    "total": [
      {
        "denom": "ustos",
        "amount": "41192446491.504000000000000000"
      }
    ]
  }
}
```
</details>

<br>


<details>
    <summary><code>GET /distribution/delegators/{delegatorAddr}/rewards/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query a delegation reward</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/rewards/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm
```

Response Example:
```json
{
    "height": "2304",
    "result": [
        {
            "denom": "ustos",
            "amount": "41864892292.314000000000000000"
        }
    ]
}
```
</details>

<br>


<details>
    <summary><code>GET /distribution/delegators/{delegatorAddr}/withdraw_address</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the rewards withdrawal address</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/withdraw_address
```

Response Example:
```json
{
    "height": "2327",
    "result": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s"
}
```
</details>

<br>

<details>
    <summary><code>GET /distribution/validators/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Validator distribution information</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm
```

Response Example:
```json
{
    "height": "2368",
    "result": {
        "operator_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
        "self_bond_rewards": [
            {
                "denom": "ustos",
                "amount": "43028052291.252000000000000000"
            }
        ],
        "val_commission": [
            {
                "denom": "ustos",
                "amount": "4780894699.028000000000000000"
            }
        ]
    }
}
```
</details>

<br>

<details>
    <summary><code>GET /distribution/validators/{validatorAddr}/outstanding_rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fee distribution outstanding rewards of a single validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm/outstanding_rewards
```

Response Example:
```json
{
    "height": "2392",
    "result": [
        {
            "denom": "ustos",
            "amount": "48293600804.120000000000000000"
        }
    ]
}
```
</details>

<br>

<details>
    <summary><code>GET /distribution/validators/{validatorAddr}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Commission and self-delegation rewards of a single validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm/rewards
```

Response Example:
```json
{
    "height": "2445",
    "result": [
        {
            "denom": "ustos",
            "amount": "44427496811.796000000000000000"
        }
    ]
}
```
</details>

<br>

<details>
    <summary><code>GET /distribution/community_pool</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Community pool parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/community_pool
```

Response Example:
```json
{
    "height": "2479",
    "result": [
        {
            "denom": "ustos",
            "amount": "1021438537.140000000000000000"
        }
    ]
}
```
</details>
<br>

<details>
    <summary><code>GET /distribution/parameters</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Fee distribution parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/parameters
```

Response Example:
```json
{
    "height": "2496",
    "result": {
        "community_tax": "0.020000000000000000",
        "base_proposer_reward": "0.010000000000000000",
        "bonus_proposer_reward": "0.040000000000000000",
        "withdraw_addr_enabled": true
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /distribution/delegators/{delegatorAddr}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Withdraw all the delegator's delegation rewards</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2/rewards
```
Request Body
```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Withdraw Rewards Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "1000"
      }
    ],
    "simulate": false
  }
}
```
Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgWithdrawDelegationReward",
                "value": {
                    "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "1000"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Withdraw Rewards Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /distribution/delegators/{delegatorAddr}/rewards/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Withdraw a delegator's delegation reward from a single validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2/rewards/stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p
```
Request Body
```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Withdraw Rewards From a Single Validator Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  }
}
```
Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgWithdrawDelegationReward",
                "value": {
                    "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Withdraw Rewards From a Single Validator Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /distribution/delegators/{delegatorAddr}/withdraw_address</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Replace the delegations' rewards withdrawal address for a new one.</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/delegators/st1wkya79c9dvqrwc7um4n9vljc0duds3z5y56j7f/withdraw_address
```
Request Body
```json
{
  "base_req": {
    "from": "st1wkya79c9dvqrwc7um4n9vljc0duds3z5y56j7f",
    "memo": "Replace the Rewards Withdrawal Address Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "withdraw_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
}
```
Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgModifyWithdrawAddress",
                "value": {
                    "delegator_address": "st1wkya79c9dvqrwc7um4n9vljc0duds3z5y56j7f",
                    "withdraw_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Replace the Rewards Withdrawal Address Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /distribution/validators/{validatorAddr}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Withdraw the validator's self-delegation and commissions rewards</summary>

Request Example:
```http request
http://127.0.0.1:1317/distribution/validators/stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p/rewards
```
Request Body
```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Withdraw the Validator's Rewards Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  }
}
```
Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgWithdrawValidatorCommission",
                "value": {
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p"
                }
            },
            {
                "type": "cosmos-sdk/MsgWithdrawDelegationReward",
                "value": {
                    "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Withdraw the Validator's Rewards Tx Example"
    }
}
```
</details>

<br>

***

## Gov

`gov` module APIs

<details>
    <summary><code>GET /gov/proposals</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query proposals information with parameters</summary>

Parameters:
```diff
+ voter               voter address
+ depositor           depositor addressvoter address
+ status              proposal status, valid values can be "deposit_period", "voting_period", "passed", "rejected"
+ limit               maximum number of items per page
+ tx.minheight        transactions on blocks with height greater or equal this value
+ tx.maxheight        transactions on blocks with height less than or equal this value
```

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals?status=passed
```

Response Example:
```json
{
  "height": "42",
  "result": [
    {
      "content": {
        "type": "cosmos-sdk/ParameterChangeProposal",
        "value": {
          "title": "Param-Change Staking MaxValidators to 100",
          "description": "This is a test to update MaxValidators to 100 in staking Module",
          "changes": [
            {
              "subspace": "staking",
              "key": "MaxValidators",
              "value": "100"
            }
          ]
        }
      },
      "id": "1",
      "proposal_status": "Passed",
      "final_tally_result": {
        "yes": "500000000000",
        "abstain": "0",
        "no": "0",
        "no_with_veto": "0"
      },
      "submit_time": "2021-08-05T20:09:08.402925192Z",
      "deposit_end_time": "2021-08-05T20:10:48.402925192Z",
      "total_deposit": [
        {
          "denom": "ustos",
          "amount": "12010000"
        }
      ],
      "voting_start_time": "2021-08-05T20:09:43.640293657Z",
      "voting_end_time": "2021-08-05T20:11:23.640293657Z"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code>GET /gov/proposals/{proposalId}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query a proposal by id</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1
```

Response Example:
```json
{
  "height": "57",
  "result": {
    "content": {
      "type": "cosmos-sdk/ParameterChangeProposal",
      "value": {
        "title": "Param-Change Staking MaxValidators to 100",
        "description": "This is a test to update MaxValidators to 100 in staking Module",
        "changes": [
          {
            "subspace": "staking",
            "key": "MaxValidators",
            "value": "100"
          }
        ]
      }
    },
    "id": "1",
    "proposal_status": "Passed",
    "final_tally_result": {
      "yes": "500000000000",
      "abstain": "0",
      "no": "0",
      "no_with_veto": "0"
    },
    "submit_time": "2021-08-05T20:09:08.402925192Z",
    "deposit_end_time": "2021-08-05T20:10:48.402925192Z",
    "total_deposit": [
      {
        "denom": "ustos",
        "amount": "12010000"
      }
    ],
    "voting_start_time": "2021-08-05T20:09:43.640293657Z",
    "voting_end_time": "2021-08-05T20:11:23.640293657Z"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /gov/proposals/{proposalId}/proposer</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query for the proposer for a proposal</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/proposer
```

Response Example:
```json
{
    "height": "0",
    "result": {
        "proposal_id": "1",
        "proposer": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
    }
}
```
</details>

<br>


<details>
    <summary><code>GET /gov/proposals/{proposalId}/deposits</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query deposits by proposal-id</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/deposits
```

Response Example:
```json
{
  "height": "0",
  "result": [
    {
      "proposal_id": "1",
      "depositor": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
      "amount": [
        {
          "denom": "ustos",
          "amount": "12000000"
        }
      ]
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code>GET /gov/proposals/{proposalId}/deposits/{depositor}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query deposit by proposalId and depositor address</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/deposits/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2
```

Response Example:
```json
{
    "height": "0",
    "result": {
        "proposal_id": "1",
        "depositor": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
        "amount": [
            {
                "denom": "ustos",
                "amount": "12000000"
            }
        ]
    }
}
```
</details>

<br>


<details>
    <summary><code>GET /gov/proposals/{proposalId}/votes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query voters information by proposal-id</summary>

Request Example:
```http request
http://127.0.0.1:1318/gov/proposals/1/votes
```

Response Example:
```json
{
    "height": "0",
    "result": []
}
```

log
```shell
I[2021-08-12|21:35:59.001] Served RPC HTTP response                     module=rest-server method=GET url=/gov/proposals/1/votes status=200 duration=2 remoteAddr=127.0.0.1:55878
```

```diff
- Reported bug: 
- The Governance API for votes(/gov/proposals/{proposalId}/votes) on a proposal returns null after voting period closes.
```
This bug has been reported [here](https://github.com/cosmos/cosmos-sdk/issues/2879).
A workaround is to use `/gov/proposals/{proposalId}`. 

</details>

<br>

<details>
    <summary><code>GET /gov/proposals/{proposalId}/votes/{voter}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query vote information by proposal Id and voter address</summary>

Request Example:
```http request
http://127.0.0.1:1318/gov/proposals/1/votes/st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh
```

Response Example:
```json
{
    "error": "'' is not a valid vote option"
}
```
log
```shell
I[2021-08-12|21:35:45.288] Served RPC HTTP response                     module=rest-server method=GET url=/gov/proposals/1/votes/st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh status=400 duration=1 remoteAddr=127.0.0.1:55872
```

```diff
- Reported bug: 
- The Governance API for voter(/gov/proposals/{proposalId}/votes/{voter}) on a proposal Always return "'' is not a valid vote option" after voting period closes.
```
This bug has been reported [here](https://github.com/cosmos/cosmos-sdk/issues/3204).
A workaround is to use `/gov/proposals/{proposalId}`.

</details>

<br>

<details>
    <summary><code>GET /gov/proposals/{proposalId}/tally</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get a proposal's tally result at the current time</summary>

```diff
- Note: 
- If the proposal is pending deposits (i.e status 'DepositPeriod') it returns an empty tally result.
```


Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/tally
```

Response Example:
```json
{
  "height": "211",
  "result": {
    "yes": "500000000000",
    "abstain": "0",
    "no": "0",
    "no_with_veto": "0"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /gov/parameters/deposit</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query gov deposit parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/parameters/deposit
```

Response Example:
```json
{
  "height": "217",
  "result": {
    "min_deposit": [
      {
        "denom": "ustos",
        "amount": "10000000"
      }
    ],
    "max_deposit_period": "100000000000"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /gov/parameters/tallying</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query governance tally parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/parameters/tallying
```

Response Example:
```json
{
  "height": "222",
  "result": {
    "quorum": "0.334000000000000000",
    "threshold": "0.500000000000000000",
    "veto": "0.334000000000000000"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /gov/parameters/voting</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query governance voting parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/parameters/voting
```

Response Example:
```json
{
  "height": "227",
  "result": {
    "voting_period": "100000000000"
  }
}
```
</details>

<br>

<details>
    <summary><code>POST /gov/proposals</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Send transaction to submit a proposal</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals
```
Request Body:
```json
{
  "base_req": {
    "from": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
    "memo": "Submit Proposal Tx Example",
    "chain_id": "test-chain",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "title": "Text Proposal",
  "description": "This is a text proposal example",
  "proposal_type": "text",
  "proposer": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
  "initial_deposit": [
    {
      "denom": "ustos",
      "amount": "1000000"
    }
  ]
}
```

Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgSubmitProposal",
        "value": {
          "content": {
            "type": "cosmos-sdk/TextProposal",
            "value": {
              "title": "Text Proposal",
              "description": "This is a text proposal example"
            }
          },
          "initial_deposit": [
            {
              "denom": "ustos",
              "amount": "1000000"
            }
          ],
          "proposer": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Submit Proposal Tx Example"
  }
}
```
</details>

<br>


<details>
    <summary><code>POST /gov/proposals/param_change</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Generate a parameter change proposal transaction</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/param_change
```
Request Body:
```json
{
  "base_req": {
    "from": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
    "memo": "Generate a parameter-change proposal Tx Example",
    "chain_id": "test-chain",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "title": "Param-Change Staking MaxValidators to 100",
  "description": "This is a test to update MaxValidators to 100 in staking Module",
  "proposer": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
  "deposit": [
    {
      "denom": "ustos",
      "amount": "10000000"
    }
  ],
  "changes": [
    {
      "subspace": "staking",
      "key": "MaxValidators",
      "value": 100
    }
  ]
}
```

Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgSubmitProposal",
                "value": {
                    "content": {
                        "type": "cosmos-sdk/ParameterChangeProposal",
                        "value": {
                            "title": "Param-Change Staking MaxValidators to 100",
                            "description": "This is a test to update MaxValidators to 100 in staking Module",
                            "changes": [
                                {
                                    "subspace": "staking",
                                    "key": "MaxValidators",
                                    "value": "100"
                                }
                            ]
                        }
                    },
                    "initial_deposit": [
                        {
                            "denom": "ustos",
                            "amount": "10000000"
                        }
                    ],
                    "proposer": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Generate a parameter-change proposal Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /gov/proposals/{proposalId}/deposits</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deposit tokens to a proposal</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/deposits
```
Request Body:
```json
{
  "base_req": {
    "from": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
    "memo": "Deposit tokens to Proposal 1 Tx Example",
    "chain_id": "test-chain",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
   "depositor": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
  "amount": [
    {
      "denom": "ustos",
      "amount": "10000000"
    }
  ]
}
```

Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgDeposit",
                "value": {
                    "proposal_id": "1",
                    "depositor": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
                    "amount": [
                        {
                            "denom": "ustos",
                            "amount": "10000000"
                        }
                    ]
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Deposit tokens to Proposal 1 Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /gov/proposals/{proposalId}/votes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Send transaction to vote a proposal</summary>

Request Example:
```http request
http://127.0.0.1:1317/gov/proposals/1/votes
```
Request Body:
```json
{
  "base_req": {
    "from": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
    "memo": "Vote Proposal 1 Tx Example",
    "chain_id": "test-chain",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "voter": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
  "option": "yes"
}
```

Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgVote",
                "value": {
                    "proposal_id": "1",
                    "voter": "st1g3saypgcxzfzpsx94lmr30gzk0rrfc892guayr",
                    "option": "Yes"
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Vote Proposal 1 Tx Example"
    }
}
```
</details>

<br>


***

## Mint
`Mint` module APIs
<details>
    <summary><code>GET /minting/parameters</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get mint module parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/minting/parameters
```

Response Example:
```json
{
  "height": "783",
  "result": {
    "mint_denom": "ustos",
    "inflation_rate_change": "0.130000000000000000",
    "inflation_max": "0.200000000000000000",
    "inflation_min": "0.070000000000000000",
    "goal_bonded": "0.670000000000000000",
    "blocks_per_year": "6311520"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /minting/inflation</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current minting inflation value</summary>

Request Example:
```http request
http://127.0.0.1:1317/minting/inflation
```

Response Example:
```json
{
  "height": "800",
  "result": "0.130016465508894587"
}
```
</details>

<br>

<details>
    <summary><code>GET /minting/annual-provisions</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current minting annual provisions value</summary>

Request Example:
```http request
http://127.0.0.1:1317/minting/annual-provisions
```

Response Example:
```json
{
  "height": "818",
  "result": "130019024060848.545708142618272810"
}
```
</details>

<br>

***

## Slashing
`slashing` module APIs
<details>
    <summary><code>GET /slashing/signing_infos</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get sign info of given all validators</summary>

Request Example:
```http request
http://127.0.0.1:1317/slashing/signing_infos
```

Response Example:
```json
{
  "height": "1379",
  "result": [
    {
      "address": "stvalcons18vm93nhrl8rx6ve22k5jqm9xzxk82fthchs2u0",
      "start_height": "0",
      "index_offset": "1378",
      "jailed_until": "1970-01-01T00:00:00Z",
      "tombstoned": false,
      "missed_blocks_counter": "0"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /slashing/parameters</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the current slashing parameters</summary>

Request Example:
```http request
http://127.0.0.1:1317/slashing/parameters
```

Response Example:
```json
{
  "height": "1398",
  "result": {
    "signed_blocks_window": "100",
    "min_signed_per_window": "0.500000000000000000",
    "downtime_jail_duration": "600000000000",
    "slash_fraction_double_sign": "0.050000000000000000",
    "slash_fraction_downtime": "0.010000000000000000"
  }
}
```
</details>

<br>

<details>
    <summary><code>POST /slashing/validators/{validatorAddr}/unjail</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Send transaction to unjail a jailed validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/slashing/validators/stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p/unjail
```
Request Body
```shell
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Unjail a Jailed Validator Tx Example",
    "chain_id": "test-chain",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  }
}
```
Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgUnjail",
        "value": {
          "address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Unjail a Jailed Validator Tx Example"
  }
}
```
</details>

<br>

***

## Staking
`staking` module APIs
<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all delegations from a delegator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/delegations
```

Response Example:
```json
{
  "height": "1441",
  "result": [
    {
      "delegator_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
      "validator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
      "shares": "500000000000.000000000000000000",
      "balance": {
        "denom": "ustos",
        "amount": "500000000000"
      }
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/delegations/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query the current delegation between a delegator and a validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/delegations/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm
```

Response Example:
```json
{
  "height": "1556",
  "result": {
    "delegator_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
    "validator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
    "shares": "500000000000.000000000000000000",
    "balance": {
      "denom": "ustos",
      "amount": "500000000000"
    }
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/redelegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all redelegations</summary>

Request Example:
```http request
http://127.0.0.1:1318/staking/redelegations
```

Response Example:
```json
{
  "height": "2823",
  "result": [
    {
      "delegator_address": "st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76",
      "validator_src_address": "stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj",
      "validator_dst_address": "stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq",
      "entries": [
        {
          "creation_height": 1909,
          "completion_time": "2021-09-02T19:33:26.890343914Z",
          "initial_balance": "10000",
          "shares_dst": "10000.000000000000000000",
          "balance": "10000"
        }
      ]
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/unbonding_delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all unbonding delegations from a delegator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2/unbonding_delegations
```
Response Example:
```json
{
  "height": "6033",
  "result": [
    {
      "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
      "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p",
      "entries": [
        {
          "creation_height": "5805",
          "completion_time": "2021-08-30T19:53:31.144199109Z",
          "initial_balance": "10000",
          "balance": "10000"
        }
      ]
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/unbonding_delegations/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query all unbonding delegations between a delegator and a validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh/unbonding_delegations/stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u
```
Response Example:
```json
{
    "height": "2742",
    "result": {
        "delegator_address": "st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh",
        "validator_address": "stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u",
        "entries": [
            {
                "creation_height": "2739",
                "completion_time": "2021-09-03T00:26:44.825391686Z",
                "initial_balance": "10000",
                "balance": "10000"
            }
        ]
    }
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/validators</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query all validators that a delegator is bonded to</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/validators
```
Response Example:
```json
{
  "height": "1739",
  "result": [
    {
      "operator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
      "consensus_pubkey": "stvalconspub1zcjduepq4j7xcu0uyakxyalnxxufv6s4895f48c7u4hrfg5d8zdgy4h4k4usg4zy96",
      "jailed": false,
      "status": 2,
      "tokens": "500000000000",
      "delegator_shares": "500000000000.000000000000000000",
      "description": {
        "moniker": "node",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "unbonding_height": "0",
      "unbonding_time": "1970-01-01T00:00:00Z",
      "commission": {
        "commission_rates": {
          "rate": "0.100000000000000000",
          "max_rate": "0.200000000000000000",
          "max_change_rate": "0.010000000000000000"
        },
        "update_time": "2021-08-03T18:57:24.382040932Z"
      },
      "min_self_delegation": "1"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/delegators/{delegatorAddr}/validators/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query a validator that a delegator is bonded to</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm
```
Response Example:
```json
{
  "height": "1937",
  "result": {
    "operator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
    "consensus_pubkey": "stvalconspub1zcjduepq4j7xcu0uyakxyalnxxufv6s4895f48c7u4hrfg5d8zdgy4h4k4usg4zy96",
    "jailed": false,
    "status": 2,
    "tokens": "500000000000",
    "delegator_shares": "500000000000.000000000000000000",
    "description": {
      "moniker": "node",
      "identity": "",
      "website": "",
      "security_contact": "",
      "details": ""
    },
    "unbonding_height": "0",
    "unbonding_time": "1970-01-01T00:00:00Z",
    "commission": {
      "commission_rates": {
        "rate": "0.100000000000000000",
        "max_rate": "0.200000000000000000",
        "max_change_rate": "0.010000000000000000"
      },
      "update_time": "2021-08-03T18:57:24.382040932Z"
    },
    "min_self_delegation": "1"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/validators</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all validator candidates</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/validators
```
By default it returns only the bonded validators.

Response Example:
```json
{
  "height": "1523",
  "result": [
    {
      "operator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
      "consensus_pubkey": "stvalconspub1zcjduepq4j7xcu0uyakxyalnxxufv6s4895f48c7u4hrfg5d8zdgy4h4k4usg4zy96",
      "jailed": false,
      "status": 2,
      "tokens": "500000000000",
      "delegator_shares": "500000000000.000000000000000000",
      "description": {
        "moniker": "node",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "unbonding_height": "0",
      "unbonding_time": "1970-01-01T00:00:00Z",
      "commission": {
        "commission_rates": {
          "rate": "0.100000000000000000",
          "max_rate": "0.200000000000000000",
          "max_change_rate": "0.010000000000000000"
        },
        "update_time": "2021-08-03T18:57:24.382040932Z"
      },
      "min_self_delegation": "1"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/validators/{validatorAddr}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query the information from a single validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm
```
Response Example:
```json
{
  "height": "1974",
  "result": {
    "operator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
    "consensus_pubkey": "stvalconspub1zcjduepq4j7xcu0uyakxyalnxxufv6s4895f48c7u4hrfg5d8zdgy4h4k4usg4zy96",
    "jailed": false,
    "status": 2,
    "tokens": "500000000000",
    "delegator_shares": "500000000000.000000000000000000",
    "description": {
      "moniker": "node",
      "identity": "",
      "website": "",
      "security_contact": "",
      "details": ""
    },
    "unbonding_height": "0",
    "unbonding_time": "1970-01-01T00:00:00Z",
    "commission": {
      "commission_rates": {
        "rate": "0.100000000000000000",
        "max_rate": "0.200000000000000000",
        "max_change_rate": "0.010000000000000000"
      },
      "update_time": "2021-08-03T18:57:24.382040932Z"
    },
    "min_self_delegation": "1"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/validators/{validatorAddr}/delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all delegations from a validator</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/validators/stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm/delegations
```
Response Example:
```json
{
  "height": "2040",
  "result": [
    {
      "delegator_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
      "validator_address": "stvaloper1l76s0ukw0r77fydhqtqpexax8m64mzaqcew3nm",
      "shares": "500000000000.000000000000000000",
      "balance": {
        "denom": "ustos",
        "amount": "500000000000"
      }
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/validators/{validatorAddr}/unbonding_delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all unbonding delegations from a validator</summary>

Request Example:
```http request
http://127.0.0.1:1318/staking/validators/stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u/unbonding_delegations
```
Response Example:
```json
{
  "height": "2920",
  "result": [
    {
      "delegator_address": "st12adksjsd7gcsn23h5jmvdygzx2lfw5q4kgq5zh",
      "validator_address": "stvaloper12adksjsd7gcsn23h5jmvdygzx2lfw5q4pyf57u",
      "entries": [
        {
          "creation_height": "2739",
          "completion_time": "2021-09-03T00:26:44.825391686Z",
          "initial_balance": "10000",
          "balance": "10000"
        }
      ]
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/pool</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the current state of the staking pool</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/pool
```
Response Example:
```json
{
  "height": "2070",
  "result": {
    "not_bonded_tokens": "0",
    "bonded_tokens": "500000000000"
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /staking/parameters</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get the current staking parameter values</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/parameters
```
Response Example:
```json
{
  "height": "2108",
  "result": {
    "unbonding_time": "1814400000000000",
    "max_validators": 100,
    "max_entries": 7,
    "historical_entries": 0,
    "bond_denom": "ustos"
  }
}
```
</details>

<br>


<details>
    <summary><code>POST /staking/delegators/{delegatorAddr}/delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Submit delegation</summary>

Request Example:

```http request
http://127.0.0.1:1317/staking/delegators/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2/delegations
```
Request Body:

```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Submit Delegation Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
   "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p",
    "amount": {
        "denom": "ustos",
        "amount": "10000"
    }
}
```

Response Example:

```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgDelegate",
                "value": {
                    "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p",
                    "amount": {
                        "denom": "ustos",
                        "amount": "10000"
                    }
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Submit Delegation Tx Example"
    }
}
```
</details>

<br>


<details>
    <summary><code>POST /staking/delegators/{delegatorAddr}/unbonding_delegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Submit an unbonding delegation</summary>

Request Example:
```http request
http://127.0.0.1:1317/staking/delegators/st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2/unbonding_delegations
```
Request Body:
```json
{
  "base_req": {
    "from": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "memo": "Submit Unbonding-delegation Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
   "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p",
    "amount": {
        "denom": "ustos",
        "amount": "10000"
    }
}
```

Response Example:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgUndelegate",
                "value": {
                    "delegator_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "validator_address": "stvaloper1xnhfx7c0nev9me835409efjj7whd672x8ky28p",
                    "amount": {
                        "denom": "ustos",
                        "amount": "10000"
                    }
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": null,
        "memo": "Submit Unbonding-delegation Tx Example"
    }
}
```
</details>

<br>

<details>
    <summary><code>POST /staking/delegators/{delegatorAddr}/redelegations</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Submit a redelegation</summary>

Request Example:
```http request
http://127.0.0.1:1318/staking/delegators/st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76/redelegations
```
Request Body:
```json
{
  "base_req": {
    "from": "st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76",
    "memo": "Submit Re-delegation Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "delegator_address": "st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76",
  "validator_src_address": "stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj",
  "validator_dst_address": "stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq",
  "amount": {
    "denom": "ustos",
    "amount": "10000"
  }
}
```

Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgBeginRedelegate",
        "value": {
          "delegator_address": "st15xlpwafgnvvs5hdk8938dp2ve6cjmy4vcf4l76",
          "validator_src_address": "stvaloper1gamc7ajhzukp08nle9z9asyfx4u4dlz53dquzj",
          "validator_dst_address": "stvaloper1zgqhnz69jppcwg9z27vtq3zq9r3du5v6vjqvpq",
          "amount": {
            "denom": "ustos",
            "amount": "10000"
          }
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Submit Re-delegation Tx Example"
  }
}
```
</details>

<br>

***

## Supply

`supply` module APIs
<details>
    <summary><code>GET /supply/total</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get total supply of coins in the chain</summary>

Request Example:
```http request
http://127.0.0.1:1317/supply/total
```

Response Example:
```json
{
  "height": "670",
  "result": [
    {
      "denom": "ustos",
      "amount": "1000013800990024"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code>GET /supply/total/{denomination}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get total supply of a single coin denomination</summary>

Request Example:
```http request
http://127.0.0.1:1317/supply/total/ustos
```

Response Example:
```json
{
  "height": "696",
  "result": "1000014336584175"
}
```
</details>

<br>

***

<!--
## Register
`Register` module APIs
<details>
    <summary><code> GET /register/staking</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query total staking state of all registered resource nodes and indexing nodes</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/staking
```

Response Example:
```json
{
  "height": "2",
  "result": {
    "TotalStakeOfResourceNodes": {
      "denom": "ustos",
      "amount": "240000000000"
    },
    "TotalStakeOfIndexingNodes": {
      "denom": "ustos",
      "amount": "120000000000"
    },
    "TotalBondedStake": {
      "denom": "ustos",
      "amount": "360000000000"
    },
    "TotalUnbondedStake": {
      "denom": "ustos",
      "amount": "0"
    },
    "TotalUnbondingStake": {
      "denom": "ustos",
      "amount": "0"
    }
  }
}
```
</details>

<br>

<details>
    <summary><code> GET /register/params</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get params of registered module</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/params
```

Response Example:
```json
{
  "height": "33",
  "result": {
    "bond_denom": "ustos",
    "unbonding_threashold_time": "180000000000",
    "unbonding_completion_time": "14000000000",
    "max_entries": 16
  }
}
```
</details>

<br>

<details>
    <summary><code> GET /register/params</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get params of registered module</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/params
```

Response Example:
```json
{
  "height": "33",
  "result": {
    "bond_denom": "ustos",
    "unbonding_threashold_time": "180000000000",
    "unbonding_completion_time": "14000000000",
    "max_entries": 16
  }
}
```
</details>

<br>


<details>
    <summary><code> GET /register/resource-nodes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get info of all registered resource nodes</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response Example:
```json
{
  "height": "56",
  "result": [
    {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode2",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
      },
      "suspend": false,
      "status": 2,
      "tokens": "200000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode2",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode3",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Agogj/9LY3N9ZGRg+rkjMQgTRaJ6u7apKePI6TCX8NUY"
      },
      "suspend": false,
      "status": 2,
      "tokens": "30000000000",
      "owner_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "description": {
        "moniker": "sds://resourceNode3",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "4",
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /register/indexing-nodes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get info of all registered indexing nodes</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/indexing-nodes
```
Response Example:
```json
{
  "height": "78",
  "result": [
    {
      "network_id": "sds://indexingNode0",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
      },
      "suspend": false,
      "status": 2,
      "tokens": "100000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://indexingNode0",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://indexingNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
      },
      "suspend": false,
      "status": 2,
      "tokens": "20000000000",
      "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
      "description": {
        "moniker": "sds://indexingNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /register/staking/address/{nodeAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get staking info of a specific node</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/staking/address/st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
```
Response Example:
```json
{
  "height": "71",
  "result": {
    "ResourceNode": {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    "BondedStake": {
      "denom": "ustos",
      "amount": "10000000000"
    },
    "UnbondingStake": {
      "denom": "ustos",
      "amount": "0"
    },
    "UnbondedStake": {
      "denom": "ustos",
      "amount": "0"
    }
  }
}
```
</details>

<br>



<details>
    <summary><code> GET /register/staking/owner/{ownerAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all staking info of a specific owner</summary>

Request Example:
```http request
http://127.0.0.1:1317/register/staking/owner/st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
```

Response Example:
```json
{
  "height": "1",
  "result": [
    {
      "IndexingNode": {
        "network_id": "sds://indexingNode0",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
        },
        "suspend": false,
        "status": 2,
        "tokens": "100000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://indexingNode0",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "100000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    },
    {
      "ResourceNode": {
        "network_id": "sds://resourceNode1",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
        },
        "suspend": false,
        "status": 2,
        "tokens": "10000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://resourceNode1",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "node_type": "7",
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "10000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    },
    {
      "ResourceNode": {
        "network_id": "sds://resourceNode2",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
        },
        "suspend": false,
        "status": 2,
        "tokens": "200000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://resourceNode2",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "node_type": "7",
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "200000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    }
  ]
}
```
</details>

<br>

***

## Proof of Traffic (PoT)
`pot` module APIs
<details>
    <summary><code> GET /pot/rewards/epoch/{epoch}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query all nodes' Pot rewards info at a specific epoch</summary>

Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/epoch/1
```

Response Example:
```json
{
  "height": "20",
  "result": [
    {
      "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
      "reward_from_mining_pool": "48186046511",
      "reward_from_traffic_pool": "196490554261"
    },
    {
      "node_address": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
      "reward_from_mining_pool": "3720930232",
      "reward_from_traffic_pool": "15173015772"
    },
    {
      "node_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "reward_from_mining_pool": "558139534",
      "reward_from_traffic_pool": "2275952365"
    },
    {
      "node_address": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
      "reward_from_mining_pool": "9860465115",
      "reward_from_traffic_pool": "40208491797"
    },
    {
      "node_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
      "reward_from_mining_pool": "8372093023",
      "reward_from_traffic_pool": "34139285489"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /pot/report/epoch/{epoch}?owner={ownerAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query nodes' Pot rewards info of a owner at a specific epoch</summary>

Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/epoch/1?owner=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
```

Response Example:
```json
{
  "height": "92",
  "result": [
    {
      "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
      "reward_from_mining_pool": "48186046511",
      "reward_from_traffic_pool": "196490554261"
    },
    {
      "node_address": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
      "reward_from_mining_pool": "3720930232",
      "reward_from_traffic_pool": "15173015772"
    },
    {
      "node_address": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
      "reward_from_mining_pool": "9860465115",
      "reward_from_traffic_pool": "40208491797"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code> GET /pot/rewards/owner/{ownerAddreess}?height={BlockHeight}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query owner's Pot rewards info at a specific height</summary>

Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/owner/st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml?height=5
```

Response Example:
```json
{
  "height": "5",
  "result": {
    "PotRewardsRecordHeight": "4",
    "PotRewardsRecordEpoch": "1",
    "NodeDetails": [
      {
        "NodeAddress": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "244676600772"
        }
      },
      {
        "NodeAddress": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "18893946004"
        }
      },
      {
        "NodeAddress": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "50068956912"
        }
      }
    ]
  }
}
```
</details>

<br>


<details>
    <summary><code>POST /pot/address/{nodeAdress}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Withdraw a node's Pot rewards</summary>

Request Example:
```http request
http://127.0.0.1:1317/pot/address/st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc/rewards
```
Request Body
```json
{
  "base_req": {
    "from": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
    "memo": "Pot withdraw Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "amount": "10000000",
  "target": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
}
```
Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "pot/MsgWithdraw",
        "value": {
          "amount": {
            "denom": "ustos",
            "amount": "10000000"
          },
          "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
          "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Pot withdraw Tx Example"
  }
}
```
</details>

<br>



<details>
    <summary><code>POST /pot/volume/report</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; create a vulume report tx</summary>

Request Example:
```http request
http://127.0.0.1:1317/pot/volume/report
```
Request Body
```json
{
  "base_req": {
    "from": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
    "memo": "Pot VolumeReport Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
  "report_reference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
  "report_epoch": "2018",
  "nodes_volume": [{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]

}
```
Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "pot/MsgVolumeReport",
        "value": {
          "nodes_volume": [
            {
              "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
              "node_volume": "500000000"
            }
          ],
          "reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
          "report_epoch": "2018",
          "report_reference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
          "reporter_owner": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Pot VolumeReport Tx Example"
  }
}
```
</details>

<br>

***

## SDS
`sds` module APIs

<details>
    <summary><code> GET /sds/simulatePrepay/{amtToPrepay}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get a simulated prepay result </summary>

Request Example:
```http request
http://127.0.0.1:1317/sds/simulatePrepay/8000000000
```

Response Example:
```json
{
  "height": "22",
  "result": "7826086956"
}
```
</details>

<br>

<details>
    <summary><code> GET /sds/uozPrice</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current uozPrice </summary>

Request Example:
```http request
http://127.0.0.1:1317/sds/uozPrice
```

Response Example:
```json
{
  "height": "64",
  "result": "1"
}
```
</details>

<br>


<details>
    <summary><code> GET /sds/uozSupply</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current uozSupply </summary>

Request Example:
```http request
http://127.0.0.1:1317/sds/uozSupply
```

Response Example:
```json
{
  "height": "97",
  "result": {
    "Remaining": "360000000000",
    "Total": "-1"
  }
}
```
</details>

<br>

***

-->

## Tendermint RPC
Tendermint APIs, such as query blocks, transactions and validator set

<details>
    <summary><code>GET /node_info</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get information about the connected node</summary>


Request Example:
```http request
http://127.0.0.1:1317/node_info
```

Response Example:
```json
{
    "node_info": {
        "protocol_version": {
            "p2p": "7",
            "block": "10",
            "app": "0"
        },
        "id": "eacd50530e1ded18b556e230f45e04c9d7dd60bb",
        "listen_addr": "tcp://0.0.0.0:26656",
        "network": "test-chain",
        "version": "0.33.9",
        "channels": "4020212223303800",
        "moniker": "node",
        "other": {
            "tx_index": "on",
            "rpc_address": "tcp://127.0.0.1:26657"
        }
    },
    "application_version": {
        "name": "",
        "server_name": "<appd>",
        "client_name": "<appcli>",
        "version": "v0.3.0",
        "commit": "",
        "build_tags": "",
        "go": "go version go1.15.11 linux/amd64",
        "build_deps": [
            "github.com/99designs/keyring@v1.1.6",
            "github.com/ChainSafe/go-schnorrkel@v0.0.0-20200405005733-88cbf1b4c40d",
            "github.com/Workiva/go-datastructures@v1.0.52",
            "..."
        ]
    }
}
```
</details>

<br>

<details>
    <summary><code>GET /blocks/{height | latest}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get a block at a specific {height | latest}</summary>

Request Example:
```http request
http://127.0.0.1:1317/blocks/latest
```

Response Example:
```json
{
    "block_id": {
        "hash": "962CA04FCF30EB1C9E1D13DEA62D6001FA19585E80F1E1C52719EBABD138C998",
        "parts": {
            "total": "1",
            "hash": "6FA93CE6D82B772EBA62278B33D9731C87A31271636442900EB87A48F14D7F23"
        }
    },
    "block": {
        "header": {
            "version": {
                "block": "10",
                "app": "0"
            },
            "chain_id": "test-chain",
            "height": "141",
            "time": "2021-08-04T17:47:23.200191253Z",
            "last_block_id": {
                "hash": "1B438DB7C3F558D0130FFBEE622A9898FDFE01BBE6FF1CD42C91FCCE4D19B33C",
                "parts": {
                    "total": "1",
                    "hash": "494E4EBF671133F9E4B0ED0588951FE98F5F1C17795E015F728AFEA0E3FF23A9"
                }
            },
            "last_commit_hash": "E9C54C235CE0608D877F4B9563196A9209069224A9F2FF3CE3A8E5D9CEBE9C85",
            "data_hash": "",
            "validators_hash": "1D91595E4BC95AF074614D180AA4FEC18E914712AB4CA78CE7819F735BB9C45D",
            "next_validators_hash": "1D91595E4BC95AF074614D180AA4FEC18E914712AB4CA78CE7819F735BB9C45D",
            "consensus_hash": "048091BC7DDC283F77BFBF91D73C44DA58C3DF8A9CBC867405D8B7F3DAADA22F",
            "app_hash": "6009E75DC5210BB09BABF7B9F1F8A9207A65CC9E83E0167F33C1749A0547EEB9",
            "last_results_hash": "",
            "evidence_hash": "",
            "proposer_address": "3B3658CEE3F9C66D332A55A9206CA611AC752577"
        },
        "data": {
            "txs": null
        },
        "evidence": {
            "evidence": null
        },
        "last_commit": {
            "height": "140",
            "round": "0",
            "block_id": {
                "hash": "1B438DB7C3F558D0130FFBEE622A9898FDFE01BBE6FF1CD42C91FCCE4D19B33C",
                "parts": {
                    "total": "1",
                    "hash": "494E4EBF671133F9E4B0ED0588951FE98F5F1C17795E015F728AFEA0E3FF23A9"
                }
            },
            "signatures": [
                {
                    "block_id_flag": 2,
                    "validator_address": "3B3658CEE3F9C66D332A55A9206CA611AC752577",
                    "timestamp": "2021-08-04T17:47:23.200191253Z",
                    "signature": "W8JjwsGOvjJD8T4iH/L7kvTP5PNzbCPKXWTqtn80uSOKEppKPmG5AerUOZ0D6F1QSjWlQS9EqVQnUbvPAYSQBw=="
                }
            ]
        }
    }
}
```
</details>

<br>

<details>
    <summary><code>GET /validatorsets/{height | latest}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get validator set at certain {height | latest}</summary>

Request Example:
```http request
http://127.0.0.1:1317/validatorsets/28
```

Response Example:
```json
{
  "height": "0",
  "result": {
    "block_height": "28",
    "validators": [
      {
        "address": "stvalcons18vm93nhrl8rx6ve22k5jqm9xzxk82fthchs2u0",
        "pub_key": "stvalconspub1zcjduepq4j7xcu0uyakxyalnxxufv6s4895f48c7u4hrfg5d8zdgy4h4k4usg4zy96",
        "proposer_priority": "0",
        "voting_power": "500000"
      }
    ]
  }
}
```
</details>

<br>

<details>
    <summary><code>GET /syncing</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Syncing state of node</summary>

Request Example:
```http request
http://127.0.0.1:1317/syncing
```

Response Example:
```json
{
  "syncing": false
}
```
</details>

<br>

***

## Transactions

Search, encode, or broadcast transactions.

<details>
    <summary><code>GET /txs/{hash}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Retrieve a transaction using its hash.</summary>

Request Example:
```http request
http://127.0.0.1:1317/txs/0CA946EBB823903004056BEA3CFAFE4F184EF616D72F38433763006534AA0E2E
```

Response Example:
```json
{
  "height": "18",
  "txhash": "0CA946EBB823903004056BEA3CFAFE4F184EF616D72F38433763006534AA0E2E",
  "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"send\"},{\"key\":\"sender\",\"value\":\"st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s\"},{\"key\":\"module\",\"value\":\"bank\"}]},{\"type\":\"transfer\",\"attributes\":[{\"key\":\"recipient\",\"value\":\"st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h\"},{\"key\":\"sender\",\"value\":\"st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s\"},{\"key\":\"amount\",\"value\":\"1000000ustos\"}]}]}]",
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
              "value": "send"
            },
            {
              "key": "sender",
              "value": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s"
            },
            {
              "key": "module",
              "value": "bank"
            }
          ]
        },
        {
          "type": "transfer",
          "attributes": [
            {
              "key": "recipient",
              "value": "st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h"
            },
            {
              "key": "sender",
              "value": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s"
            },
            {
              "key": "amount",
              "value": "1000000ustos"
            }
          ]
        }
      ]
    }
  ],
  "gas_wanted": "200000",
  "gas_used": "65927",
  "tx": {
    "type": "cosmos-sdk/StdTx",
    "value": {
      "msg": [
        {
          "type": "cosmos-sdk/MsgSend",
          "value": {
            "from_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
            "to_address": "st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h",
            "amount": [
              {
                "denom": "ustos",
                "amount": "1000000"
              }
            ]
          }
        }
      ],
      "fee": {
        "amount": [
          {
            "denom": "ustos",
            "amount": "100"
          }
        ],
        "gas": "200000"
      },
      "signatures": [
        {
          "pub_key": {
            "type": "tendermint/PubKeySecp256k1",
            "value": "A4oRGeSYDImfg5OhXPPOQ1p0Sepc5PkxhCV3sDe5uNao"
          },
          "signature": "0NOxqgG7s7v54lnwkRJfDGV2SZrWhmE7M2A2lQs4T2le3WOnYrdF8LXrVGR06uwhBRNcwQE4kZxxHeYbZjUXhQ=="
        }
      ],
      "memo": ""
    }
  },
  "timestamp": "2021-08-05T03:16:39Z"
}
```
</details>
<br>

<details>
    <summary><code>GET /txs</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Search transactions.</summary>

parameters
```diff
+ message.action      transaction events such as 'message.action=send' which results in the following endpoint: 'GET /txs?message.action=send'.
+ message.sender      transaction tags with sender: 'GET /txs?message.action=send&message.sender=st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s'
+ page                page number
+ limit               maximum number of items per page
+ tx.minheight        transactions on blocks with height greater or equal this value
+ tx.maxheight        transactions on blocks with height less than or equal this value
```

Request Example:
```http request
http://127.0.0.1:1317/txs?message.action=send&message.sender=st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s
```

Response Example:
```json
{
  "total_count": "1",
  "count": "1",
  "page_number": "1",
  "page_total": "1",
  "limit": "30",
  "txs": [
    {
      "height": "18",
      "txhash": "0CA946EBB823903004056BEA3CFAFE4F184EF616D72F38433763006534AA0E2E",
      "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"send\"},{\"key\":\"sender\",\"value\":\"st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s\"},{\"key\":\"module\",\"value\":\"bank\"}]},{\"type\":\"transfer\",\"attributes\":[{\"key\":\"recipient\",\"value\":\"st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h\"},{\"key\":\"sender\",\"value\":\"st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s\"},{\"key\":\"amount\",\"value\":\"1000000ustos\"}]}]}]",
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
                  "value": "send"
                },
                {
                  "key": "sender",
                  "value": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s"
                },
                {
                  "key": "module",
                  "value": "bank"
                }
              ]
            },
            {
              "type": "transfer",
              "attributes": [
                {
                  "key": "recipient",
                  "value": "st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h"
                },
                {
                  "key": "sender",
                  "value": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s"
                },
                {
                  "key": "amount",
                  "value": "1000000ustos"
                }
              ]
            }
          ]
        }
      ],
      "gas_wanted": "200000",
      "gas_used": "65927",
      "tx": {
        "type": "cosmos-sdk/StdTx",
        "value": {
          "msg": [
            {
              "type": "cosmos-sdk/MsgSend",
              "value": {
                "from_address": "st1l76s0ukw0r77fydhqtqpexax8m64mzaq04830s",
                "to_address": "st1rw6xln8xaa532key7dmcznwlv62lvs54h96h6h",
                "amount": [
                  {
                    "denom": "ustos",
                    "amount": "1000000"
                  }
                ]
              }
            }
          ],
          "fee": {
            "amount": [
              {
                "denom": "ustos",
                "amount": "100"
              }
            ],
            "gas": "200000"
          },
          "signatures": [
            {
              "pub_key": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A4oRGeSYDImfg5OhXPPOQ1p0Sepc5PkxhCV3sDe5uNao"
              },
              "signature": "0NOxqgG7s7v54lnwkRJfDGV2SZrWhmE7M2A2lQs4T2le3WOnYrdF8LXrVGR06uwhBRNcwQE4kZxxHeYbZjUXhQ=="
            }
          ],
          "memo": ""
        }
      },
      "timestamp": "2021-08-05T03:16:39Z"
    }
  ]
}
```
</details>
<br>

<details>
    <summary><code>POST /txs</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Broadcast a signed tx to a full node</summary>

The tx must be a signed StdTx. The supported broadcast modes include "block"(return after tx commit), "sync"(return afer CheckTx) and "async"(return right away).

Request Example:

```http request
http://127.0.0.1:1317/txs
```

Request Body:
```json
{
  "tx": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgSend",
        "value": {
          "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
          "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
          "amount": [
            {
              "denom": "ustos",
              "amount": "2000000"
            }
          ]
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": [
      {
        "pub_key": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "AolrbtnyTqnxmIjQJTmQfo/Gb2LlN9XPO/Qb2tSI/eRh"
        },
        "signature": "THrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWw=="
      }
    ],
    "memo": "Send Tx Example"
  },
  "mode": "block"
}
```

Response Example:

```json
{
    "height": "3495",
    "txhash": "3F96F021622ED95820D425522319FBE9C4510200FB18A2E18D75A209ABF05323",
    "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"send\"},{\"key\":\"sender\",\"value\":\"st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2\"},{\"key\":\"module\",\"value\":\"bank\"}]},{\"type\":\"transfer\",\"attributes\":[{\"key\":\"recipient\",\"value\":\"st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6\"},{\"key\":\"sender\",\"value\":\"st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2\"},{\"key\":\"amount\",\"value\":\"2000000ustos\"}]}]}]",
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
                            "value": "send"
                        },
                        {
                            "key": "sender",
                            "value": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
                        },
                        {
                            "key": "module",
                            "value": "bank"
                        }
                    ]
                },
                {
                    "type": "transfer",
                    "attributes": [
                        {
                            "key": "recipient",
                            "value": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6"
                        },
                        {
                            "key": "sender",
                            "value": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
                        },
                        {
                            "key": "amount",
                            "value": "2000000ustos"
                        }
                    ]
                }
            ]
        }
    ],
    "gas_wanted": "200000",
    "gas_used": "63379"
}
```

Block log
```shell
I[2021-08-08|14:53:19.215] Executed block                               module=state height=3495 validTxs=1 invalidTxs=0
I[2021-08-08|14:53:19.220] Committed state                              module=state height=3495 txs=1 appHash=FA3D11545126DED06F31890C4B0E83B985AEB54DE7FC2
```

Check this Tx
```http request
http://127.0.0.1:1317/txs/3F96F021622ED95820D425522319FBE9C4510200FB18A2E18D75A209ABF05323
```

Response
```json
{
    "height": "3495",
    "txhash": "3F96F021622ED95820D425522319FBE9C4510200FB18A2E18D75A209ABF05323",
    "raw_log": "[{\"msg_index\":0,\"log\":\"\",\"events\":[{\"type\":\"message\",\"attributes\":[{\"key\":\"action\",\"value\":\"send\"},{\"key\":\"sender\",\"value\":\"st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2\"},{\"key\":\"module\",\"value\":\"bank\"}]},{\"type\":\"transfer\",\"attributes\":[{\"key\":\"recipient\",\"value\":\"st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6\"},{\"key\":\"sender\",\"value\":\"st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2\"},{\"key\":\"amount\",\"value\":\"2000000ustos\"}]}]}]",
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
                            "value": "send"
                        },
                        {
                            "key": "sender",
                            "value": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
                        },
                        {
                            "key": "module",
                            "value": "bank"
                        }
                    ]
                },
                {
                    "type": "transfer",
                    "attributes": [
                        {
                            "key": "recipient",
                            "value": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6"
                        },
                        {
                            "key": "sender",
                            "value": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
                        },
                        {
                            "key": "amount",
                            "value": "2000000ustos"
                        }
                    ]
                }
            ]
        }
    ],
    "gas_wanted": "200000",
    "gas_used": "63379",
    "tx": {
        "type": "cosmos-sdk/StdTx",
        "value": {
            "msg": [
                {
                    "type": "cosmos-sdk/MsgSend",
                    "value": {
                        "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                        "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
                        "amount": [
                            {
                                "denom": "ustos",
                                "amount": "2000000"
                            }
                        ]
                    }
                }
            ],
            "fee": {
                "amount": [
                    {
                        "denom": "ustos",
                        "amount": "100"
                    }
                ],
                "gas": "200000"
            },
            "signatures": [
                {
                    "pub_key": {
                        "type": "tendermint/PubKeySecp256k1",
                        "value": "AolrbtnyTqnxmIjQJTmQfo/Gb2LlN9XPO/Qb2tSI/eRh"
                    },
                    "signature": "THrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWw=="
                }
            ],
            "memo": "Send Tx Example"
        }
    },
    "timestamp": "2021-08-08T18:53:14Z"
}
```

Check this block
```http request
http://127.0.0.1:1317/blocks/3495
```

Response
```json
{
    "block_id": {
        "hash": "082FD6C7397FD7F298D36289678242F0CDE2737DB4D9630B1AE62919A08057D0",
        "parts": {
            "total": "1",
            "hash": "DFB4268FAB528270752EB30FC3A8FFD67BB87B46856B3596A57057E01254A2DF"
        }
    },
    "block": {
        "header": {
            "version": {
                "block": "10",
                "app": "0"
            },
            "chain_id": "test-chain",
            "height": "3495",
            "time": "2021-08-08T18:53:14.172144192Z",
            "last_block_id": {
                "hash": "AE9834662BBEE22FC3C5E4F10CEEC64564AB9401A950BCC3AA795EA42F7612C0",
                "parts": {
                    "total": "1",
                    "hash": "AA0A15014CAE1BC085E104EEEDB06399205932B2E82551477EB10D8BF33190FE"
                }
            },
            "last_commit_hash": "EBB097637FF021777AAAA233064FE0E2B3F5BF1E63FF2D92DC06C8422F6441E6",
            "data_hash": "86B32C45FDF5B55C1B4BD6B943AE7BA86B1D03E4B7220280A51918389B6CD097",
            "validators_hash": "46DA95672ADBB099305219FB1C2B4A07A536984F94B9FD800DE0E3216ED375E5",
            "next_validators_hash": "46DA95672ADBB099305219FB1C2B4A07A536984F94B9FD800DE0E3216ED375E5",
            "consensus_hash": "048091BC7DDC283F77BFBF91D73C44DA58C3DF8A9CBC867405D8B7F3DAADA22F",
            "app_hash": "5FFFD8BD063FBFDD6F3C30D75212AC4E13527948E757F491BF1488E396B5E217",
            "last_results_hash": "",
            "evidence_hash": "",
            "proposer_address": "38DD39B8E028C18399B21BD8CE78B433D3B61C0D"
        },
        "data": {
            "txs": [
                "2QEoKBapCkKoo2GaChQ07pN7D55YXeTxpV5cplLzrt15RhIUklkfkbrzqcI4RHfgxEybfe5YA/waEAoFdXN0b3MSBzIwMDAwMDASEgoMCgV1c3RvcxIDMTAwEMCaDBpqCibrWumHIQKJa27Z8k6p8ZiI0CU5kH6Pxm9i5TfVzzv0G9rUiP3kYRJATHrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWyIPU2VuZCBUeCBFeGFtcGxl"
            ]
        },
        "evidence": {
            "evidence": null
        },
        "last_commit": {
            "height": "3494",
            "round": "0",
            "block_id": {
                "hash": "AE9834662BBEE22FC3C5E4F10CEEC64564AB9401A950BCC3AA795EA42F7612C0",
                "parts": {
                    "total": "1",
                    "hash": "AA0A15014CAE1BC085E104EEEDB06399205932B2E82551477EB10D8BF33190FE"
                }
            },
            "signatures": [
                {
                    "block_id_flag": 2,
                    "validator_address": "38DD39B8E028C18399B21BD8CE78B433D3B61C0D",
                    "timestamp": "2021-08-08T18:53:14.172144192Z",
                    "signature": "MSNnYWdyczRWkYGuuoiD4G2XaezOzJZfsfNQsh/yfEI+ky191BSDj/Avn1gGEJIZ9k66lHCy+krqp8YyUX9LAw=="
                }
            ]
        }
    }
}
```
```diff
- Note: 
Steps to get the above 'Request Body'
```
1. Use
```http request
http://127.0.0.1:1317/bank/accounts/st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6/transfers
```
Or:
```shell
./build/stchaincli tx send st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6 2000000ustos --fees 100ustos --home=./build/node/stchaincli --chain-id=test-chain --keyring-backend=test --memo "Send Tx Example" --generate-only > unsigned_send_tx.json`
```

to get the same `unsigned_send_tx.json`

2. Use
```shell
./build/stchaincli tx sign ./unsigned_send_tx.json --signature-only --output-document=./signed_send_tx.json --from st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2 --home=./build/node/stchaincli --keyring-backend=test --chain-id=test-chain --sequence 6 --account-number 0
```

to get the same `signed_send_tx.json`

3. Merge `unsigned_send_tx.json` and `signed_send_tx.json`

</details>

<br>

<details>
    <summary><code>POST /txs/encode</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Encode a transaction to the Amino wire format</summary>

Request Example:
```http request
http://127.0.0.1:1317/txs/encode
```
Request Body:
```json
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "cosmos-sdk/MsgSend",
                "value": {
                    "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
                    "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
                    "amount": [
                        {
                            "denom": "ustos",
                            "amount": "2000000"
                        }
                    ]
                }
            }
        ],
        "fee": {
            "amount": [
                {
                    "denom": "ustos",
                    "amount": "100"
                }
            ],
            "gas": "200000"
        },
        "signatures": [
            {
                "pub_key": {
                    "type": "tendermint/PubKeySecp256k1",
                    "value": "AolrbtnyTqnxmIjQJTmQfo/Gb2LlN9XPO/Qb2tSI/eRh"
                },
                "signature": "THrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWw=="
            }
        ],
        "memo": "Encoding Tx Example"
    }
}
```

Response Example:
```json
{
  "tx": "3QEoKBapCkKoo2GaChQ07pN7D55YXeTxpV5cplLzrt15RhIUklkfkbrzqcI4RHfgxEybfe5YA/waEAoFdXN0b3MSBzIwMDAwMDASEgoMCgV1c3RvcxIDMTAwEMCaDBpqCibrWumHIQKJa27Z8k6p8ZiI0CU5kH6Pxm9i5TfVzzv0G9rUiP3kYRJATHrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWyITRW5jb2RpbmcgVHggRXhhbXBsZQ=="
}
```
</details>

<br>

<details>
    <summary><code>POST /txs/decode</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Decode a transaction from the Amino wire format</summary>

Request Example:
```http request
http://127.0.0.1:1317/txs/decode
```
Request Body:
```json
{"tx":"3QEoKBapCkKoo2GaChQ07pN7D55YXeTxpV5cplLzrt15RhIUklkfkbrzqcI4RHfgxEybfe5YA/waEAoFdXN0b3MSBzIwMDAwMDASEgoMCgV1c3RvcxIDMTAwEMCaDBpqCibrWumHIQKJa27Z8k6p8ZiI0CU5kH6Pxm9i5TfVzzv0G9rUiP3kYRJATHrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWyITRW5jb2RpbmcgVHggRXhhbXBsZQ=="}
```

Response Example:
```json
{
  "height": "0",
  "result": {
    "msg": [
      {
        "type": "cosmos-sdk/MsgSend",
        "value": {
          "from_address": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2",
          "to_address": "st1jfv3lyd67w5uywzywlsvgnym0hh9sqlujrw5l6",
          "amount": [
            {
              "denom": "ustos",
              "amount": "2000000"
            }
          ]
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": [
      {
        "pub_key": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "AolrbtnyTqnxmIjQJTmQfo/Gb2LlN9XPO/Qb2tSI/eRh"
        },
        "signature": "THrgfsKFIVlZvwzI7rHh3nRdC2VXJhaPDMyolZEsWklDmkxI7ecEA4bQgmkgXDpS7suKGvApsUIxeG4Um0vzWw=="
      }
    ],
    "memo": "Encoding Tx Example"
  }
}
```
</details>

<br>

***

## Register
`Register` module APIs
<details>
    <summary><code> GET /register/staking</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query total staking state of all registered resource nodes and indexing nodes</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/staking
```

#### Response Example:
```json
{
  "height": "2",
  "result": {
    "TotalStakeOfResourceNodes": {
      "denom": "ustos",
      "amount": "240000000000"
    },
    "TotalStakeOfIndexingNodes": {
      "denom": "ustos",
      "amount": "120000000000"
    },
    "TotalBondedStake": {
      "denom": "ustos",
      "amount": "360000000000"
    },
    "TotalUnbondedStake": {
      "denom": "ustos",
      "amount": "0"
    },
    "TotalUnbondingStake": {
      "denom": "ustos",
      "amount": "0"
    }
  }
}
```
</details>

<br>

<details>
    <summary><code> GET /register/params</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get params of registered module</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/params
```

#### Response Example:
```json
{
  "height": "33",
  "result": {
    "bond_denom": "ustos",
    "unbonding_threashold_time": "180000000000",
    "unbonding_completion_time": "14000000000",
    "max_entries": 16
  }
}
```
</details>

<br>

<details>
    <summary><code> GET /register/params</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get params of registered module</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/params
```

#### Response Example:
```json
{
  "height": "33",
  "result": {
    "bond_denom": "ustos",
    "unbonding_threashold_time": "180000000000",
    "unbonding_completion_time": "14000000000",
    "max_entries": 16
  }
}
```
</details>

<br>


<details>
    <summary><code> GET /register/resource-nodes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get info of all registered resource nodes</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/resource-nodes
```

#### Response Example:
```json
{
  "height": "56",
  "result": [
    {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode2",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
      },
      "suspend": false,
      "status": 2,
      "tokens": "200000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode2",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://resourceNode3",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Agogj/9LY3N9ZGRg+rkjMQgTRaJ6u7apKePI6TCX8NUY"
      },
      "suspend": false,
      "status": 2,
      "tokens": "30000000000",
      "owner_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "description": {
        "moniker": "sds://resourceNode3",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "4",
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /register/indexing-nodes</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get info of all registered indexing nodes</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

#### Response Example:
```json
{
  "height": "78",
  "result": [
    {
      "network_id": "sds://indexingNode0",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
      },
      "suspend": false,
      "status": 2,
      "tokens": "100000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://indexingNode0",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "creation_time": "0001-01-01T00:00:00Z"
    },
    {
      "network_id": "sds://indexingNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"
      },
      "suspend": false,
      "status": 2,
      "tokens": "20000000000",
      "owner_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
      "description": {
        "moniker": "sds://indexingNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "creation_time": "0001-01-01T00:00:00Z"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /register/staking/address/{nodeAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get staking info of a specific node</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/staking/address/st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
```

#### Response Example:
```json
{
  "height": "71",
  "result": {
    "ResourceNode": {
      "network_id": "sds://resourceNode1",
      "pubkey": {
        "type": "tendermint/PubKeySecp256k1",
        "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
      },
      "suspend": false,
      "status": 2,
      "tokens": "10000000000",
      "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
      "description": {
        "moniker": "sds://resourceNode1",
        "identity": "",
        "website": "",
        "security_contact": "",
        "details": ""
      },
      "node_type": "7",
      "creation_time": "0001-01-01T00:00:00Z"
    },
    "BondedStake": {
      "denom": "ustos",
      "amount": "10000000000"
    },
    "UnbondingStake": {
      "denom": "ustos",
      "amount": "0"
    },
    "UnbondedStake": {
      "denom": "ustos",
      "amount": "0"
    }
  }
}
```
</details>

<br>



<details>
    <summary><code> GET /register/staking/owner/{ownerAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get all staking info of a specific owner</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/register/staking/owner/st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
```

#### Response Example:
```json
{
  "height": "1",
  "result": [
    {
      "IndexingNode": {
        "network_id": "sds://indexingNode0",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"
        },
        "suspend": false,
        "status": 2,
        "tokens": "100000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://indexingNode0",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "100000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    },
    {
      "ResourceNode": {
        "network_id": "sds://resourceNode1",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"
        },
        "suspend": false,
        "status": 2,
        "tokens": "10000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://resourceNode1",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "node_type": "7",
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "10000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    },
    {
      "ResourceNode": {
        "network_id": "sds://resourceNode2",
        "pubkey": {
          "type": "tendermint/PubKeySecp256k1",
          "value": "A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"
        },
        "suspend": false,
        "status": 2,
        "tokens": "200000000000",
        "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
        "description": {
          "moniker": "sds://resourceNode2",
          "identity": "",
          "website": "",
          "security_contact": "",
          "details": ""
        },
        "node_type": "7",
        "creation_time": "0001-01-01T00:00:00Z"
      },
      "BondedStake": {
        "denom": "ustos",
        "amount": "200000000000"
      },
      "UnbondingStake": {
        "denom": "ustos",
        "amount": "0"
      },
      "UnbondedStake": {
        "denom": "ustos",
        "amount": "0"
      }
    }
  ]
}
```
</details>

<br>

***

## Proof of Traffic (PoT)
`Pot` module APIs
<details>
    <summary><code> GET /pot/rewards/epoch/{epoch}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query all nodes' Pot rewards info at a specific epoch</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/epoch/1
```

#### Response Example:
```json
{
  "height": "20",
  "result": [
    {
      "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
      "reward_from_mining_pool": "48186046511",
      "reward_from_traffic_pool": "196490554261"
    },
    {
      "node_address": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
      "reward_from_mining_pool": "3720930232",
      "reward_from_traffic_pool": "15173015772"
    },
    {
      "node_address": "st1a4a4q2h7anjpf0kergjpyee078667znfmzjl0z",
      "reward_from_mining_pool": "558139534",
      "reward_from_traffic_pool": "2275952365"
    },
    {
      "node_address": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
      "reward_from_mining_pool": "9860465115",
      "reward_from_traffic_pool": "40208491797"
    },
    {
      "node_address": "st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2",
      "reward_from_mining_pool": "8372093023",
      "reward_from_traffic_pool": "34139285489"
    }
  ]
}
```
</details>

<br>


<details>
    <summary><code> GET /pot/report/epoch/{epoch}?owner={ownerAddress}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query nodes' Pot rewards info of a owner at a specific epoch</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/epoch/1?owner=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
```

#### Response Example:
```json
{
  "height": "92",
  "result": [
    {
      "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
      "reward_from_mining_pool": "48186046511",
      "reward_from_traffic_pool": "196490554261"
    },
    {
      "node_address": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
      "reward_from_mining_pool": "3720930232",
      "reward_from_traffic_pool": "15173015772"
    },
    {
      "node_address": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
      "reward_from_mining_pool": "9860465115",
      "reward_from_traffic_pool": "40208491797"
    }
  ]
}
```
</details>

<br>

<details>
    <summary><code> GET /pot/rewards/owner/{ownerAddreess}?height={BlockHeight}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Query owner's Pot rewards info at a specific height</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/pot/rewards/owner/st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml?height=5
```

#### Response Example:
```json
{
  "height": "5",
  "result": {
    "PotRewardsRecordHeight": "4",
    "PotRewardsRecordEpoch": "1",
    "NodeDetails": [
      {
        "NodeAddress": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "244676600772"
        }
      },
      {
        "NodeAddress": "st1uk8w4kn7mkvc560p2aght702qs658rrsthehhq",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "18893946004"
        }
      },
      {
        "NodeAddress": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "MatureTotalReward": {
          "denom": "ustos",
          "amount": "0"
        },
        "ImmatureTotalReward": {
          "denom": "ustos",
          "amount": "50068956912"
        }
      }
    ]
  }
}
```
</details>

<br>


<details>
    <summary><code>POST /pot/address/{nodeAdress}/rewards</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Withdraw a node's Pot rewards</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/pot/address/st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc/rewards
```
##### Request Body
```json
{
  "base_req": {
    "from": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
    "memo": "Pot withdraw Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "amount": "10000000",
  "target": "st1xnhfx7c0nev9me835409efjj7whd672xs6d2m2"
}
```
#### Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "pot/MsgWithdraw",
        "value": {
          "amount": {
            "denom": "ustos",
            "amount": "10000000"
          },
          "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
          "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Pot withdraw Tx Example"
  }
}
```
</details>

<br>



<details>
    <summary><code>POST /pot/volume/report</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; create a vulume report tx</summary>

#### Request Example:
```http request
http://127.0.0.1:1317/pot/volume/report
```
##### Request Body
```json
{
  "base_req": {
    "from": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
    "memo": "Pot VolumeReport Tx Example",
    "chain_id": "test-chain",
    "account_number": "0",
    "gas": "200000",
    "gas_adjustment": "1.2",
    "fees": [
      {
        "denom": "ustos",
        "amount": "100"
      }
    ],
    "simulate": false
  },
  "reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
  "report_reference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
  "report_epoch": "2018",
  "nodes_volume": [{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]

}
```
#### Response Example:
```json
{
  "type": "cosmos-sdk/StdTx",
  "value": {
    "msg": [
      {
        "type": "pot/MsgVolumeReport",
        "value": {
          "nodes_volume": [
            {
              "node_address": "st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc",
              "node_volume": "500000000"
            }
          ],
          "reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
          "report_epoch": "2018",
          "report_reference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
          "reporter_owner": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"
        }
      }
    ],
    "fee": {
      "amount": [
        {
          "denom": "ustos",
          "amount": "100"
        }
      ],
      "gas": "200000"
    },
    "signatures": null,
    "memo": "Pot VolumeReport Tx Example"
  }
}
```
</details>

<br>

***

## SDS
`SDS` module APIs

<details>
    <summary><code> GET /sds/simulatePrepay/{amtToPrepay}</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get a simulated prepay result </summary>

#### Request Example:
```http request
http://127.0.0.1:1317/sds/simulatePrepay/8000000000
```

#### Response Example:
```json
{
  "height": "22",
  "result": "7826086956"
}
```
</details>

<br>

<details>
    <summary><code> GET /sds/uozPrice</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current uozPrice </summary>

#### Request Example:
```http request
http://127.0.0.1:1317/sds/uozPrice
```

#### Response Example:
```json
{
  "height": "64",
  "result": "1"
}
```
</details>

<br>


<details>
    <summary><code> GET /sds/uozSupply</code> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Get current uozSupply </summary>

#### Request Example:
```http request
http://127.0.0.1:1317/sds/uozSupply
```

#### Response Example:
```json
{
  "height": "97",
  "result": {
    "Remaining": "360000000000",
    "Total": "-1"
  }
}
```
</details>

<br>
