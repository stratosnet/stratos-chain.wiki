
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

<!--
## `Register` Module

### Transactions

#### -[`create-resource-node`](#-create-resource-node)

Create a new resource node

```shell
Usage:
  stchaincli tx register create-resource-node [flags]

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
  -h, --help                     help for delegate
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resource4" --node-type=1 --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"440467"},"msgs":[{"type":"register/MsgCreateResourceNode","value":{"network_id":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-resource4","identity":"","website":"","security_contact":"","details":""},"node_type":"1: computation"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3 --trust-node
height: 6
txhash: EF9E16EFF4EBCBFCE86500F4994C75184888DC33ABD7128106D2C5E620356EE3
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"pub_key","value":"eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_resource_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: pub_key
      value: eb5ae9872103f1e8d359ac296469155f76d7b9ddff793a06de4e0370d9e293616ca28add2116
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_resource_node
    - key: module
      value: register
info: ""
gaswanted: 440467
gasused: 438155
tx:
  msg:
  - network_id: sds://resourcenode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-resource4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: '1: computation'
  fee:
    amount: []
    gas: 440467
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      T1QrJ9VfhDjud3tu8Ql4ge/6CdOJAY2s4LpVoUVo5E5reNaEGBCwsBbKXH1qvKnAXV6mVl
      yAXKQ5BqT7DCEqxQ==
  memo: ""
timestamp: "2021-09-21T18:04:31Z"
```

Check if the new resource node in the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "14",
    "result": [
        {
            "network_id": "sds://resourcenode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resource4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "1: computation",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
    ...
      ]
}
```

</details>

<br>

#### -[`update-resource-node`](#-update-resource-node)

Update a resource node info

```shell
Usage:
  stchaincli tx register update-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-resource-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-type int             The value of node_type is determined by the three node types('storage', 'database'', and 'computation') and their arbitrary combinations.
                                  Suppose, we define:
                                        computation     = 1,
                                        database        = 2,
                                        storage         = 4,
                                  Then, their combinations:
                                        computation && database                         = 1 + 2 = 3,
                                        computation && storage                          = 1 + 4 = 5,
                                        database && storage                             = 2 + 4 = 6,
                                        computation && database && storage              = 1 + 2 + 4 = 7,
                                  As a result, the value of node_type should be one of the following digits:
                                        1:  "computation",
                                        2:  "database",
                                        3:  "computation/database",
                                        4:  "storage",
                                        5:  "computation/storage",
                                        6:  "database/storage",
                                        7:  "computation/database/storage"
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=1 --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-resource-node --network-id="sds://resourceNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-resourceNode4" --node-type=7 --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"355375"},"msgs":[{"type":"register/MsgUpdateResourceNode","value":{"network_id":"sds://resourceNode1","description":{"moniker":"sds-resourceNode4","identity":"","website":"","security_contact":"","details":""},"node_type":"7","network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: "" 
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7 --trust-node
height: 338
txhash: D2D7FF629C8AAB12699B1A45F8BC92A206F006B789E2A0E2818AC39F89AD05B7
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_resource_node"},{"key":"module","value":"register"}]},{"type":"update_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_resource_node
    - key: module
      value: register
  - type: update_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 355375
gasused: 354093
tx:
  msg:
  - network_id: sds://resourceNode1
    description:
      moniker: sds-resourceNode4
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    node_type: "7"
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 355375
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      0WxDQ9a1CowrgSwjUHw9aVLResnfAyJ2Rn7f/VbeLXQjgaOh5qwuMkiYvHHtlljwdcrJj3
      R0zeOKoxNRVbOrLw==
  memo: ""
timestamp: "2021-09-21T19:47:44Z"
```

Check if the new resource node info has been modified using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
    "height": "363",
    "result": [
        {
            "network_id": "sds://resourceNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-resourceNode4",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "node_type": "7",
            "creation_time": "2021-09-21T18:04:36.076486361Z"
        },
        ...
      ]
}
```

</details>

<br>


#### -[`remove-resource-node`](#-remove-resource-node)

remove a resource node

```shell
Usage:
  stchaincli tx register remove-resource-node <resource_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-resource-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-resource-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"345418"},"msgs":[{"type":"register/MsgRemoveResourceNode","value":{"resource_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1 --trust-node
height: 801
txhash: 2D41BF5B5B4CBBDECABA898A1263134C055FA0C788AF6B35B0929100E9C06DD1
codespace: ""
code: 0
data: 0C08B8ABAA8A061094A9A7EE01
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_resource_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_resource_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-38568376"},{"key":"unbonding_mature_time","value":"2021-09-21T22:32:24-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_resource_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_resource_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-38568376"
    - key: unbonding_mature_time
      value: "2021-09-21T22:32:24-04:00"
info: ""
gaswanted: 345418
gasused: 344226
tx:
  msg:
  - resource_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 345418
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZKyB9BFHP+6eyOmZ5rKOwvEd/+zpDnlH80iQfp4SPhBdgUcJnjf3KIYfGjKQL/taylCTcF
      I54k9yuZy4j1s+bQ==
  memo: ""
timestamp: "2021-09-22T02:32:05Z"

```

Check if the resource node has been removed from the resource-node list using REST API
```http request
http://127.0.0.1:1317/register/resource-nodes
```

Response:
```json
{
  "height": "832",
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


#### -[`create-indexing-node`](#-create-indexing-node)

Create a new indexing node

```shell
Usage:
  stchaincli tx register create-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for create-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --pubkey string             The Bech32 encoded PubKey of the node
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register create-indexing-node --network-id="sds://newIndexingNode1" --amount=1000000000ustos --pubkey=stsdsp2p1addwnpepq0c7356e4s5kg6g4tamd0wwalaun5pk7fcphpk0zjdskeg52m5s3vyqvl9r --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds-newIndexingNode1" --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"1","fee":{"amount":[],"gas":"429140"},"msgs":[{"type":"register/MsgCreateIndexingNode","value":{"network_id":"sds://newIndexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"},"value":{"denom":"ustos","amount":"1000000000"},"owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds-newIndexingNode1","identity":"","website":"","security_contact":"","details":""}}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D --trust-node
height: 6
txhash: D3485700464CDE64E5FD31E8232526FEDA18E475127FBB08A2523FB9FFCF623D
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"create_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"1000000000"}]},{"type":"message","attributes":[{"key":"action","value":"create_indexing_node"},{"key":"module","value":"register"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: create_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "1000000000"
  - type: message
    attributes:
    - key: action
      value: create_indexing_node
    - key: module
      value: register
info: ""
gaswanted: 429140
gasused: 426918
tx:
  msg:
  - network_id: sds://newIndexingNode1
    pubkey:
    - 3
    - 241
    - 232
    - 211
    - 89
    - 172
    - 41
    - 100
    - 105
    - 21
    - 95
    - 118
    - 215
    - 185
    - 221
    - 255
    - 121
    - 58
    - 6
    - 222
    - 78
    - 3
    - 112
    - 217
    - 226
    - 147
    - 97
    - 108
    - 162
    - 138
    - 221
    - 33
    - 22
    value:
      denom: ustos
      amount: "1000000000"
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    description:
      moniker: sds-newIndexingNode1
      identity: ""
      website: ""
      security_contact: ""
      details: ""
  fee:
    amount: []
    gas: 429140
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      ZPhZ0OOf8jr/8EwenTcRUO2S2h3D+EcBOpq5te/0cgF+xnA6snUYqqumubU/ycAqHzFUpN
      wM0lGrBlMZQaM+qQ==
  memo: ""
timestamp: "2021-09-22T13:16:42Z"
```

</details>

#### -[`indexing_node_reg_vote`](#-indexing_node_reg_vote)

Indexing nodes vote for the registration of a new indexing node

Note: a newly created indexing node needs 7 days to be voted by other active indexing nodes

```shell
Usage:
  stchaincli tx register indexing_node_reg_vote [flags]

Flags:
  -a, --account-number uint                The account number of the signing account (offline mode only)
  -b, --broadcast-mode string              Transaction broadcasting mode (sync|async|block) (default "sync")
      --candidate-network-address string    (default "The network address of the candidate PP node")
      --candidate-owner-address string      (default "The owner address of the candidate PP node")
      --dry-run                            ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string                        Fees to pay along with transaction; eg: 10uatom
      --from string                        Name or address of private key with which to sign
      --gas string                         gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float               adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string                  Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only                      Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                               help for indexing_node_reg_vote
      --indent                             Add indent to JSON response
      --keyring-backend string             Select keyring's backend (os|file|test) (default "os")
      --ledger                             Use a connected Ledger device
      --memo string                        Memo to send along with transaction
      --node string                        <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --opinion                            Opinion of the vote for the registration of Indexing node.
  -s, --sequence uint                      The sequence number of the signing account (offline mode only)
      --trust-node                         Trust connected full node (don't verify proofs for responses) (default true)
      --voter-network-address string        (default "The address of the PP node that made the vote.")
  -y, --yes                                Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya  --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34 --trust-node
{"chain_id":"test-chain","account_number":"0","sequence":"2","fee":{"amount":[],"gas":"359747"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 988350C44872B61D88C50DC1D2A3629AA1C4C7D8D45E37D03FB7A7ED43720E34
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Here, we add up one more indexing node voting

```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register indexing_node_reg_vote --candidate-network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx  --from=user
0 --candidate-owner-address=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --opinion=true --voter-network-address=st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 374807
{"chain_id":"test-chain","account_number":"0","sequence":"3","fee":{"amount":[],"gas":"374807"},"msgs":[{"type":"register/MsgIndexingNodeRegistrationVote","value":{"candidate_network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","candidate_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","opinion":true,"voter_network_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","voter_owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: CEA81289CA8D4CE88CF902F6A6F0256436A03598E7FDD2EC9919F5B3DC0D218C
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
```

Check if the new indexing node info has benn modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "59",
    "result": [
        {
            "network_id": "sds://newIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 0,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds-newIndexingNode1",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T12:59:17.716682594Z"
        },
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


#### -[`update-indexing-node`](#-update-indexing-node)

Update indexing node info

```shell
Usage:
  stchaincli tx register update-indexing-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
  -b, --broadcast-mode string     Transaction broadcasting mode (sync|async|block) (default "sync")
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string               Fees to pay along with transaction; eg: 10uatom
      --from string               Name or address of private key with which to sign
      --gas string                gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float      adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string         Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                      help for update-indexing-node
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --keyring-backend string    Select keyring's backend (os|file|test) (default "os")
      --ledger                    Use a connected Ledger device
      --memo string               Memo to send along with transaction
      --moniker string            The node's name
      --network-address string     (default "The address of the PP node")
      --network-id string         The network id of the node
      --node string               <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --trust-node                Trust connected full node (don't verify proofs for responses) (default true)
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register update-indexing-node --network-id="sds://updatedIndexingNode1" --from=user0 --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --moniker="sds://indexingNode2" --network-address=st1880rh8f0585ek4476lcf279y2trm5q493zrfdx --gas=auto
gas estimate: 361570
{"chain_id":"test-chain","account_number":"0","sequence":"4","fee":{"amount":[],"gas":"361570"},"msgs":[{"type":"register/MsgUpdateIndexingNode","value":{"network_id":"sds://updatedIndexingNode1","description":{"moniker":"sds://indexingNode2","identity":"","website":"","security_contact":"","details":""},"network_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ../stchaincli query tx 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83 --trust-node
height: 386
txhash: 41D0433545FC360DB6F17C4C7B82947F58C7D2E34A1AD5D387EB5CD82CF20C83
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"update_indexing_node"},{"key":"module","value":"register"}]},{"type":"update_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"network_address","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: update_indexing_node
    - key: module
      value: register
  - type: update_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: network_address
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
info: ""
gaswanted: 361570
gasused: 360288
tx:
  msg:
  - network_id: sds://updatedIndexingNode1
    description:
      moniker: sds://indexingNode2
      identity: ""
      website: ""
      security_contact: ""
      details: ""
    network_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 361570
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      OtQSVTPs40pf5IfnY0KTmok73fkJywj9HUFM+Tb8mnINoWnmnk3K4+SNuniIZKptnf8+kZ
      j+Q/wGzp+ZoA1nGA==
  memo: ""
timestamp: "2021-09-22T13:48:29Z"

```

Check if the new indexing node info has been modified using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "387",
    "result": [
        {
            "network_id": "sds://updatedIndexingNode1",
            "pubkey": {
                "type": "tendermint/PubKeySecp256k1",
                "value": "A/Ho01msKWRpFV9217nd/3k6Bt5OA3DZ4pNhbKKK3SEW"
            },
            "suspend": false,
            "status": 2,
            "tokens": "1000000000",
            "owner_address": "st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml",
            "description": {
                "moniker": "sds://indexingNode2",
                "identity": "",
                "website": "",
                "security_contact": "",
                "details": ""
            },
            "creation_time": "2021-09-22T13:16:47.931105673Z"
        },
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


#### -[`remove-indexing-node`](#-remove-indexing-node)

Remove an indexing node

```shell
Usage:
  stchaincli tx register remove-indexing-node <indexing_node_address> <owner_address> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for remove-indexing-node
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
```

Output:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx register remove-indexing-node st1880rh8f0585ek4476lcf279y2trm5q493zrfdx st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --keyring-backend=test --chain-id=test-chain --gas=auto
gas estimate: 339643
{"chain_id":"test-chain","account_number":"0","sequence":"5","fee":{"amount":[],"gas":"339643"},"msgs":[{"type":"register/MsgRemoveIndexingNode","value":{"indexing_node_address":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```

Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44 --trust-node
height: 434
txhash: 0028D5DEFDD9959844826AF5C2A83137C6D85EF668A1372EF9FF82566601DA44
codespace: ""
code: 0
data: 0C08B0EAAC8A0610C6FACE9C03
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"remove_indexing_node"},{"key":"module","value":"register"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"unbonding_indexing_node","attributes":[{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"indexing_node","value":"st1880rh8f0585ek4476lcf279y2trm5q493zrfdx"},{"key":"ozone_limit_changes","value":"-1002777777"},{"key":"unbonding_mature_time","value":"2021-09-22T09:52:48-04:00"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: remove_indexing_node
    - key: module
      value: register
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: unbonding_indexing_node
    attributes:
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: indexing_node
      value: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    - key: ozone_limit_changes
      value: "-1002777777"
    - key: unbonding_mature_time
      value: "2021-09-22T09:52:48-04:00"
info: ""
gaswanted: 339643
gasused: 338361
tx:
  msg:
  - indexing_node_address: st1880rh8f0585ek4476lcf279y2trm5q493zrfdx
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 339643
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      BKyLQlxYbntV2r0bVUzsb7LTMER62NNuJO5dtZLUYIFAbXzs6vUrYf0wZtIwbnsTw89saz
      ian5XAjsx/9fLe2g==
  memo: ""
timestamp: "2021-09-22T13:52:29Z"

```

Check if the indexing node has been removed from the indexing-node list using REST API
```http request
http://127.0.0.1:1317/register/indexing-nodes
```

Response:
```json
{
    "height": "451",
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

### Query Command:

#### [`get-resource-nodes`](#get-resource-nodes)

Query all resource nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-resource-nodes [flags]

Flags:
      --details string            The node's (optional) details
      --height int                Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                      help for get-resource-nodes
      --identity string           The optional identity signature (ex. UPort or Keybase)
      --indent                    Add indent to JSON response
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-id string         The network id of the node
      --node string               <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --security-contact string   The node's (optional) security contact email
      --trust-node                Trust connected full node (don't verify proofs for responses)
      --website string            The node's (optional) website
```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --network-id="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'
```

Query by moniker:

```shell
stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-resource-nodes --moniker="sds://resourceNode1;sds://resourceNode2" --trust-node
'[{"network_id":"sds://resourceNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"Aynu8/vLk2kcjxEitE2AMh3rdsdJz+aFJTSnxFAa6gFH"},"suspend":false,"status":2,"tokens":"10000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode1","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://resourceNode2","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A5VeIG1rLTen1OhuYu6GARowrCi6HrHlGukHOMIQfs8s"},"suspend":false,"status":2,"tokens":"200000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://resourceNode2","identity":"","website":"","security_contact":"","details":""},"node_type":"7","creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

#### [`get-indexing-nodes`](#get-indexing-nodes)

Query all indexing nodes by network id or moniker

```shell
Usage:
  stchaincli query register get-indexing-nodes [flags]

Flags:
      --height int          Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help                help for get-indexing-nodes
      --indent              Add indent to JSON response
      --ledger              Use a connected Ledger device
      --moniker string      (optional) The name of the node
      --network-id string   (optional) The network id of the node
      --node string         <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node          Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query by network-id:

```shell
stchaincli query register get-indexing-nodes --network-id="sds://indexingNode1;sds://indexingNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --network-id="sds://indexingNode0;sds://indexingNode0" --trust-node
'[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}];[{"network_id":"sds://indexingNode0","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"A48JBiFMX4UzKcDSXGMWvYdyLWOYgJhDweLfeQJqiVlN"},"suspend":false,"status":2,"tokens":"100000000000","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","description":{"moniker":"sds://indexingNode0","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

Query by moniker:

```shell
stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1;sds://indexingeNode2" --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query register get-indexing-nodes --moniker="sds://indexingNode1" --trust-node
'[{"network_id":"sds://indexingNode1","pubkey":{"type":"tendermint/PubKeySecp256k1","value":"AoblppsE5u7s1P4B61gUW5/L4aZEIjWk4skTbanT1rwj"},"suspend":false,"status":2,"tokens":"20000000000","owner_address":"st1k3whylvzwk64ewhhlk3v3kc2w65u09493y6de2","description":{"moniker":"sds://indexingNode1","identity":"","website":"","security_contact":"","details":""},"creation_time":"0001-01-01T00:00:00Z"}]'

```

</details>

<br>

***

## `Sds` Module

### Transactions

#### -[`upload`](#-upload)

Create and sign a file upload tx

```shell
Usage:
  stchaincli tx sds upload [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --file-hash string         Hash of uploaded file
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for upload
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
      --uploader string          Uploader of file
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
./stchaincli tx sds upload --from=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --file-hash=010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --uploader=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
{"chain_id":"test-chain","account_number":"1","sequence":"0","fee":{"amount":[],"gas":"346363"},"msgs":[{"type":"sds/MsgFileUpload","value":{"file_hash":"AQofwLgt07A1O1npA4juorc97sqHKVW0FOvJns0+PB8=","reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","uploader":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
./stchaincli query tx 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF --trust-node
height: 2250
txhash: 7CF369137DA74FD5475FE6B36D1DC83300A3B7B75FFA4F999C702905DBFE89BF
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"FileUpload","attributes":[{"key":"reporter","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"uploader","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"file_hash","value":"010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f"}]},{"type":"message","attributes":[{"key":"action","value":"FileUploadTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: FileUpload
    attributes:
    - key: reporter
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: uploader
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: file_hash
      value: 010a1fc0b82dd3b0353b59e90388eea2b73deeca872955b414ebc99ecd3e3c1f
  - type: message
    attributes:
    - key: action
      value: FileUploadTx
    - key: module
      value: sds
info: ""
gaswanted: 346363
gasused: 345204
tx:
  msg:
  - file_hash:
    - 1
    - 10
    - 31
    - 192
    - 184
    - 45
    - 211
    - 176
    - 53
    - 59
    - 89
    - 233
    - 3
    - 136
    - 238
    - 162
    - 183
    - 61
    - 238
    - 202
    - 135
    - 41
    - 85
    - 180
    - 20
    - 235
    - 201
    - 158
    - 205
    - 62
    - 60
    - 31
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    uploader: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 346363
  signatures:
  - |
    pubkey: stpub1addwnpepqw8sjp3pf30c2vefcrf9ccckhkrhyttrnzqfss7put0hjqn239v56mfh4x4
    signature: !!binary |
      jqRzHFN1tpxYFq+WQ+C+6JPAit+PLC1Lo80LUPS5kl4o4V6s7VLALtjgVlP3WWnxXd3vwL
      dI8am241lM3cO0GQ==
  memo: ""
timestamp: "2021-09-22T17:38:42Z"
```

</details>

<br>

#### -[`prepay`](#-prepay)

Create and sign a prepay tx

```shell
Usage:
  stchaincli tx sds prepay <from_address> <coins> [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for prepay
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
```shell
root@b6bddd9cd818:/stchaind#  ./stchaincli tx sds prepay user0 9000000000000ustos --home=node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 325912
{"chain_id":"test-chain","account_number":"0","sequence":"6","fee":{"amount":[],"gas":"325912"},"msgs":[{"type":"sds/MsgPrepay","value":{"sender":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml","coins":[{"denom":"ustos","amount":"9000000000000"}]}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

```
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02 --trust-node
height: 1629
txhash: 89D72683F3CD80F92937ACEAF2C2A9134B8ECC42707A89FBDB89AAC15E87BD02
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"Prepay","attributes":[{"key":"reporter","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"},{"key":"coins","value":"9000000000000ustos"},{"key":"purchased","value":"346151175213"}]},{"type":"message","attributes":[{"key":"action","value":"SdsPrepayTx"},{"key":"module","value":"sds"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: Prepay
    attributes:
    - key: reporter
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    - key: coins
      value: 9000000000000ustos
    - key: purchased
      value: "346151175213"
  - type: message
    attributes:
    - key: action
      value: SdsPrepayTx
    - key: module
      value: sds
info: ""
gaswanted: 325912
gasused: 324630
tx:
  msg:
  - sender: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
    coins:
    - denom: ustos
      amount: "9000000000000"
  fee:
    amount: []
    gas: 325912
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      Kqa1HFhkl6xcLjt/Seqq0Ue3vD7dw6DrS//W8OyoKw4u1DnPs0m3QIpYqDtiw8ZxnvkwTr
      tv7qkOQWL5sdANmg==
  memo: ""
timestamp: "2021-09-22T16:07:48Z"

```

</details>

<br>

### Query Command:

#### [`upload`](#upload)

Query uploaded file info by hash

```shell
Usage:
  stchaincli query sds upload <file_hash> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for upload
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds upload 010A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --trust-node
"FileInfo:{\n\t\tHeight:\t\t\t\t2250\n  \t\tReporter:\t\t\tst1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya\n  \t\tUploader:\t\t\tst1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml\n\t}"
```

</details>

<br>


#### [`prepay`](#prepay)

Query balance of prepayment in volume Pool

```shell
Usage:
  stchaincli query sds prepay <acct_addr> [flags]

Flags:
      --height int    Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help          help for prepay
      --indent        Add indent to JSON response
      --ledger        Use a connected Ledger device
      --node string   <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node    Trust connected full node (don't verify proofs for responses)
```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query sds prepay st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --trust-node
"9000000000000"

```

</details>

<br>

***

## `Pot` Module

### Transactions

#### -[`report`](#-report)

Create and sign a file pot volume report tx

```shell
Usage:
  stchaincli tx pot report [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --epoch string             the epoch when this PoT message reported.
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for report
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --nodes-volume string      a string of KEY-VALUE pairs. The KEY is 'node_address' and the VALUE is the proof of traffic of this node
      --reference string          the hash used as a reference to this PoT report
      --reporter-addr string     the node address of reporter
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation

```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot report --reporter-addr=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --epoch=1 --reference=100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --nodes-volume '[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}]' --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --from=user0 --gas=auto
gas estimate: 596984
{"chain_id":"test-chain","account_number":"0","sequence":"7","fee":{"amount":[],"gas":"596984"},"msgs":[{"type":"pot/MsgVolumeReport","value":{"nodes_volume":[{"node_address":"st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc","node_volume":"500000000"}],"reporter":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","report_epoch":"1","report_reference":"100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F","reporter_owner":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""
````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB --trust-node
height: 1786
txhash: 5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"volume_report"},{"key":"module","value":"pot"},{"key":"sender","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"}]},{"type":"volume_report","attributes":[{"key":"total_consumed_ozone","value":"500000000.000000000000000000"},{"key":"report_reference","value":"31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"},{"key":"report_epoch","value":"1"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: volume_report
    - key: module
      value: pot
    - key: sender
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
  - type: volume_report
    attributes:
    - key: total_consumed_ozone
      value: "500000000.000000000000000000"
    - key: report_reference
      value: "31303041314643304238324444334230333533423539453930333838454541324237334445454341383732393535423431344542433939454344334533433146"
    - key: report_epoch
      value: "1"
info: ""
gaswanted: 596984
gasused: 594702
tx:
  msg:
  - nodes_volume:
    - node_address: st1s8jrv3kp0petj2tu0y95tnnn7yyu2v8p0dfmuc
      node_volume: "500000000"
    reporter: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    report_epoch: "1"
    report_reference: 100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F
    reporter_owner: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 596984
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      WhACsa5AnAdTl6MKUZLt0FuVOvg0DKLk8s6MCRv6J6ggFm5QzbXIVijtPd15nhRsgKmtBi
      T4+GX+7XXfmWo4fA==
  memo: ""
timestamp: "2021-09-22T16:34:54Z"
```

check volume report using query command

```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

Also, we can get a concise response from REST API

```http request
http://127.0.0.1:1317/pot/report/epoch/1
```
Response:
```json
{
    "height": "1819",
    "result": {
        "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
        "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
        "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
    }
}
```

</details>

<br>

#### -[`withdraw`](#-withdraw)

withdraw Pot reward

```shell
Usage:
  stchaincli tx pot withdraw [flags]

Flags:
  -a, --account-number uint      The account number of the signing account (offline mode only)
      --amount string            Amount of coins to withdraw
  -b, --broadcast-mode string    Transaction broadcasting mode (sync|async|block) (default "sync")
      --dry-run                  ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fees string              Fees to pay along with transaction; eg: 10uatom
      --from string              Name or address of private key with which to sign
      --gas string               gas limit to set per-transaction; set to "auto" to calculate required gas automatically (default 200000) (default "200000")
      --gas-adjustment float     adjustment factor to be multiplied against the estimate returned by the tx simulation; if the gas limit is set manually this flag is ignored  (default 1)
      --gas-prices string        Gas prices to determine the transaction fee (e.g. 10uatom)
      --generate-only            Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible and the node operates offline)
  -h, --help                     help for withdraw
      --indent                   Add indent to JSON response
      --keyring-backend string   Select keyring's backend (os|file|test) (default "os")
      --ledger                   Use a connected Ledger device
      --memo string              Memo to send along with transaction
      --node string              <host>:<port> to tendermint rpc interface for this chain (default "tcp://localhost:26657")
      --node-address string      The address of the node to withdraw
  -s, --sequence uint            The sequence number of the signing account (offline mode only)
      --trust-node               Trust connected full node (don't verify proofs for responses) (default true)
  -y, --yes                      Skip tx broadcasting prompt confirmation
```

<details>
  <summary><b>Example</b></summary>

Tx command:
```shell
stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
```
Output:
````shell
root@b6bddd9cd818:/stchaind# ./stchaincli tx pot withdraw --amount=100ustos --from=st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml --node-address=st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya --home=./node/stchaincli --chain-id=test-chain --keyring-backend=test --gas=auto
gas estimate: 331105
{"chain_id":"test-chain","account_number":"0","sequence":"10","fee":{"amount":[],"gas":"331105"},"msgs":[{"type":"pot/MsgWithdraw","value":{"amount":{"denom":"ustos","amount":"100"},"node_address":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya","owner_address":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}}],"memo":""}

confirm transaction before signing and broadcasting [y/N]: y
height: 0
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[]'
logs: []
info: ""
gaswanted: 0
gasused: 0
tx: null
timestamp: ""

````
Check this tx:
```shell
root@b6bddd9cd818:/stchaind# ./stchaincli query tx 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784 --trust-node
height: 1875
txhash: 4206108D0DE0CEEB2432DC872945DCAE0CCE1F4F3458E1D3626FFEF7F2F82784
codespace: ""
code: 0
data: ""
rawlog: '[{"msg_index":0,"log":"","events":[{"type":"message","attributes":[{"key":"action","value":"withdraw"},{"key":"module","value":"pot"},{"key":"sender","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]},{"type":"withdraw","attributes":[{"key":"amount","value":"100ustos"},{"key":"node_address","value":"st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya"},{"key":"owner_address","value":"st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml"}]}]}]'
logs:
- msgindex: 0
  log: ""
  events:
  - type: message
    attributes:
    - key: action
      value: withdraw
    - key: module
      value: pot
    - key: sender
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  - type: withdraw
    attributes:
    - key: amount
      value: 100ustos
    - key: node_address
      value: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    - key: owner_address
      value: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
info: ""
gaswanted: 331105
gasused: 329823
tx:
  msg:
  - amount:
      denom: ustos
      amount: "100"
    node_address: st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya
    owner_address: st1w0l3aamanqn2z2x4nqzpnlf0qa7sdjvmsc2yml
  fee:
    amount: []
    gas: 331105
  signatures:
  - |
    pubkey: stpub1addwnpepqdhhdmc8lnp56dalaqg6srxk73xw3h39reay2lxr404nxa48y06wkggd8d7
    signature: !!binary |
      t0S0KQ+VPoq1ZqNfUvOB46i30xjJ/yKSmoBlQ58BrA4a+b3IDEZiQDvkv7D2rhKse8JjwR
      QOtYdPL113+vXV+A==
  memo: ""
timestamp: "2021-09-22T16:55:23Z"

```

</details>

<br>

### Query Command:

#### [`report`](#report)

Query volume report by epoch

```shell
Usage:
  stchaincli query pot report [flags]

Flags:
      --epoch string   the epoch when this PoT message reported.
      --height int     Use a specific height to query state at (this can error if the node is pruning state)
  -h, --help           help for report
      --indent         Add indent to JSON response
      --ledger         Use a connected Ledger device
      --node string    <host>:<port> to Tendermint RPC interface for this chain (default "tcp://localhost:26657")
      --trust-node     Trust connected full node (don't verify proofs for responses)

```

<details>
  <summary><b>Example</b></summary>

Query command:
```shell
stchaincli query pot report --epoch=1 --trust-node
```
Output:
```shell
root@e347e141646c:/stchaind# ./stchaincli query pot report --epoch=1 --trust-node
epoch: "1"
reference: |-
  {
    "Reporter": "st1v0r46n9vr62q3xac80xmtsf5sct3qazp7azfya",
    "ReportReference": "100A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F",
    "TxHash": "5F5E9A23057D4E079F74E24B24D80A33C3908E55A89A6C3B8235529CA3EF71CB"
  }

```

</details>

<br>

***
-->