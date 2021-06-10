# SC Tx and Query Commands

## Table of Contents

[Governance(GOV) Module](#gov)

> [Transactions](#gov_tx)

>> [Submit Proposal](#gov_submitproposal_tx)

>> [Deposit](#gov_deposit_tx)

>> [Vote](#gov_vote_tx)

> [Queries](#gov_qu)

>> [Single Proposal Query](#gov_single_proposal_qu)

>> [Proposals Query](#gov_proposals_qu)

>> [Single Vote Query](#gov_single_vote_qu)

>> [Votes Query](#gov_votes_qu)

>> [Single deposit Query](#gov_single_deposit_qu)

>> [Deposits Query](#gov_deposits_qu)


[Register Module](#register)

> [Transactions](#register_tx)

>> [Create Resource Node](#register_create_resource_node_tx)

>> [Remove Resource Node](#register_remove_resource_node_tx)

>> [Create Indexing Node](#register_create-indexing-node_tx)

>> [Remove Indexing Node](#register_remove_indexing_node_tx)


> [Queries](#register_qu)

>> [Get Resource Nodes](#register_get_resource_nodes_qu)

>> [Get Indexing Nodes](#register_get_indexing_nodes_qu)

>> [Get Network Ids](#register_get_network_ids_qu)



[SDS Module](#sds)

> [Transactions](#sds_tx)

>> [File Upload](#sds_file_upload_tx)

>> [Prepay ](#sds_prepay_tx)


> [Queries](#sds_qu)

>> [Upload Query](#sds_upload_qu)

>> [Prepay Query](#sds_prepay_qu)





[Upgrade Module](#upgrade)

> [Transactions](#upgrade_tx)

>> [Software Upgrade](#upgrade_software_upgrade_tx)

>> [Cancel Software Upgrade](#upgrade_cancel_software_upgrade_tx)


> [Queries](#upgrade_qu)

>> [Plan Query](#upgrade_plan_qu)

>> [Applied Query](#upgrade_applied_qu)



[Transfer Transaction](#transfer)

> [Transaction command](#transfer_tx)

> [Transaction API](#transfer_api)


[Node self-staking Transaction](#selfstaking)

> [Transaction command](#selfstaking_tx)


[WithdrawRewards Transactions](#withdrawrewards )

> [Transaction commands](#withdrawrewards_txs)

> > [WithdrawRewards Transaction](#withdrawrewards_tx)

> > [WithdrawRewardsAll Transaction](#withdrawrewardsall_tx)

> [Transaction API](#withdrawrewards_api)


[Delegate Transactions](#delegate)

> [Transaction commands](#delegate_txs)

> > [Delegate Transaction](#delegate_tx)

> > [Redelegate Transaction](#redelegate_tx)

> [Query commands](#delegate_qu)

> > [Delegation Query](#delegate_qu_single)

> > [Delegations Query](#delegate_qu_all)

> [Transaction API](#delegate_api)



[Proof of Traffic(PoT) report transaction](#pot)
> [Transaction commands](#pot_tx)

> [Query commands](#pot_qu)

> [Transaction API](#pot_api)





[Register create-resource-node transaction](#reg_resource)
> [Transaction commands](#reg_resource_tx)

> [Resource node query](#reg_resource_qu)

> [Network address query](#reg_network_addr_qu)

[Register remove-resource-node transaction](#reg_rm_resource)
> [Transaction commands](#reg_rm_resource_tx)

[Register create-indexing-node transaction](#reg_indexing)
> [Transaction commands](#reg_indexing_tx)

> [Indexing node query](#reg_indexing_qu)

[Register remove-indexing-node transaction](#reg_rm_indexing)
> [Transaction commands](#reg_rm_indexing_tx)


***

<a name="gov"/>

## Governance(GOV) Module

<a name="gov_tx"/>

### GOV  Transactions:

<a name="gov_submitproposal_tx"/>

#### GOV Submit-proposal Transaction Command: 

Submit a proposal along with an initial deposit. Proposal title, description, type and deposit can be given directly or through a proposal JSON file.	

````go
stratos-chaincli tx gov submit-proposal <from> [flags]
````

- flags: 
  1. title: title of proposal.
  2. description: description of proposal.
  3. type: proposalType of proposal, types: text/parameter_change/software_upgrade
  4. deposit: deposit of proposal
  5. proposal: proposal file path (if this path is given, other proposal flags are ignored)


Example:

````go
stratos-chaincli tx gov submit-proposal --title="test1" --description="test1" --type="text" --deposit=1000000ustos --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

or: 
````go
stratos-chaincli tx gov submit-proposal --proposal="path/to/proposal.json" --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync

# Where proposal.json contains:
{
  "title": "test1",
  "description": "test1",
  "type": "test",
  "deposit": "1000000ustos"
}
````

<a name="gov_deposit_tx"/>

#### GOV Deposit Transaction Command: 

Deposit tokens for an active proposal.	

````go
stratos-chaincli tx gov deposit [proposal-id] [deposit]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
  2. deposit: deposit of proposal.


Example:

````go
./stratos-chaincli tx gov deposit 1 100000ustos --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="gov_vote_tx"/>

#### GOV Vote Transaction Command: 

Vote for an active proposal, options: yes/no/no_with_veto/abstain.

````go
stratos-chaincli tx gov vote [proposal-id] [option]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
  2. option: yes/no/no_with_veto/abstain.


Example:

````go
stratos-chaincli tx gov vote 1 yes --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg--home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````


<a name="gov_qu"/>

### GOV  Queries:

<a name="gov_single_proposal_qu"/>

#### GOV Single Proposal Query Command: 

Query details of a single proposal.

````go
stratos-chaincli gov proposal [proposal-id]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
 

Example:

````go
stratos-chaincli query gov proposals 1 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_proposals_qu"/>

#### GOV Proposals Query Command: 

Query proposals with optional filters.

````go
stratos-chaincli gov proposals [flags]
````

- flags: 
  1. depositor: filter by proposals deposited on by depositor
  2. voter: filter by proposals voted on by voted
  3. status: filter proposals by proposal status, status: deposit_period/voting_period/passed/rejected
  4. page: pagination page of proposals to query for
  5. limit: pagination limit of proposals to query for
 

Example:

````go
stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --depositor st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --voter st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --page=1 --limit=100 --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --status passed --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````


<a name="gov_single_vote_qu"/>

#### GOV Single Vote Query Command: 

Query details for a single vote on a proposal given its identifier.

````go
stratos-chaincli gov vote [proposal-id] [voter-addr]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
  2. voter-addr: address of voter
   

Example:

````go
stratos-chaincli query gov vote 1 st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````


<a name="gov_votes_qu"/>

#### GOV Votes Query Command: 

Query vote details for a single proposal by its identifier.

````go
stratos-chaincli gov votes [proposal-id] [flags]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

- flags: 
  1. page: pagination page of proposals to query for
  2. limit: pagination limit of proposals to query for
    

Example:

````go
stratos-chaincli query gov votes 1 --page=2 --limit=100 --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov deposit 1 st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

````



<a name="gov_single_deposit_qu"/>

#### GOV Single Deposit Query Command: 

Query details for a single proposal deposit on a proposal by its identifier.

````go
stratos-chaincli gov deposit [proposal-id] [depositer-addr]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
  2. address of depositor

Example:

````go
stratos-chaincli query gov deposit 1 st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

````

<a name="gov_deposits_qu"/>

#### GOV Deposits Query Command: 

Query details for all deposits on a proposal.
````go
stratos-chaincli gov deposits [proposal-id]
````

- params: 
  1. proposal-id: it can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"


Example:

````go
stratos-chaincli query gov deposits 1 --home=node0/stratos-chaincli --chain-id=test-chain-localnet

````

***

<a name="register"/>

## Register Module



<a name="register_tx"/>  

### Transactions:

<a name="register_create_resource_node_tx"/>

#### Register  Create Resource Node Transaction Command: 

Create and sign a new resource node.



````go
stratos-chaincli tx register create-resource-node [from] [pubKey] [amount] [network-id] [node-type] [moniker] [identity] [website][security_contact] [details]

````

- params and flags: 

  1. from: the sender(owner) address. The *from* is also the message signer.

  2. pubKey: the Bech32 encoded PubKey of the node.

  3. amount: the amount of coins to bond.

  4. network-id: the network address of the node.

  5. moniker: the node's name.

  6. identity: the optional identity signature (ex. UPort or Keybase).

  7. website: the node's website.

  8. security_contact: the node's security contact email.

  9. details: the node's details.

  10. type: the value of node_type is determined by the three node types('storage', 'database'', and 'computation') and their arbitrary combinations:

      1:  "computation",
      	

      2:  "database",
      	

      3:  "computation/database",
      	

      4:  "storage",
      	

      5:  "computation/storage",
      	

      6:  "database/storage",
      	

      7:  "computation/database/storage"

Example:

````go
stratos-chaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=10000000ustos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --node-type=7 --moniker=r1 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync

````



<a name="register_remove_resource_node_tx"/>

#### Register  Remove Resource Node Transaction Command: 

Remove an existing resource node transaction.



````go
stratos-chaincli tx register remove-resource-node [resource_node_addr] [owner_addr]

````

- params: 
  1. resource_node_addr: the address of the resource node, in the format of Bech32 encoded, that will be removed.
  2. owner_addr: the owner address of this resource node to be removed, in the format of Bech32 encoded. The owner is also the signer of this transaction.

Example:

````go
stratos-chaincli tx register remove-resource-node "st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f" "st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3"
 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync

````



<a name="register_create-indexing-node_tx"/>

#### Register  Create Indexing Node Transaction Command: 

Create a new indexing node transaction.



````go
stratos-chaincli tx register create-indexing-node [from] [pubKey] [amount] [network-id] [moniker] [identity] [website][security_contact] [details]

````

- params: 
  1. params and flags: 
     1. from: the sender(owner) address. The *from* is also the message signer.
     2. pubKey: the Bech32 encoded PubKey of the node.
     3. amount: the amount of coins to bond.
     4. network-id: the network address of the node.
     5. moniker: the node's name.
     6. identity: the optional identity signature (ex. UPort or Keybase).
     7. website: the node's website.
     8. security_contact: the node's security contact email.
     9. details: the node's details.

Example:

````go
stratos-chaincli tx register create-indexing-node --network-id="sds://resourcenode2" --amount=10000000ustos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --moniker=r2 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````



<a name="register_remove_indexing_node_tx"/>

#### Register  Remove Indexing Node Transaction Command: 

Remove an existing indexing node transaction.



````go
stratos-chaincli tx register remove-indexing-node [resource_node_addr] [owner_addr]

````

- params: 
  1. resource_node_addr: the address of the resource node, in the format of Bech32 encoded, that will be removed.
  2. owner_addr: the owner address of this resource node to be removed, in the format of Bech32 encoded. The owner is also the signer of this transaction.

Example:

````go
stratos-chaincli tx register remove-indexing-node st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync

````



<a name="register_qu"/>

### Queries:

<a name="register_get_resource_nodes_qu"/>

#### Register Get Resource Nodes Command: 

Query all resource nodes by network id(s) or name(s).

````go
stratos-chaincli query register get-resource-nodes [network-id1;network-id2 | moniker1;moniker2]
````

- parameters:
  1. network-id: find all resource nodes with this  network-id. Multiple network ids can be provided, separated by ";"
  2.  moniker: find all resource nodes with this name. Multiple monikers can be added, separated by ";"



Example:

````go
stratos-chaincli query register get-resource-nodes --network-id="sds://resourcenode1;sds://resourcenode9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

or 
stratos-chaincli query register get-resource-nodes --moniker="r1;r9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

````



<a name="register_get_indexing_nodes_qu"/>

#### Register Get Indexing Nodes Command: 

Query all indexing nodes by network id(s) or name(s).

````go
stratos-chaincli query register get-indexing-nodes [network-id1;network-id2 | moniker1;moniker2]
````

- parameters:
  1. network-id: find all resource nodes with this  network-id. Multiple network ids can be provided, separated by ";"
  2.  moniker: find all resource nodes with this name. Multiple monikers can be added, separated by ";"



Example:

````go
stratos-chaincli query register get-indexing-nodes --network-id="sds://resourcenode2" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

or 
stratos-chaincli query register get-indexing-nodes --moniker="r2" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

````



<a name="register_get_network_ids_qu"/>

#### Register Get Network Ids Command: 

Query all network ids  of registered nodes.

````go
stratos-chaincli query register get-network-ids --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````



Example:

````go
stratos-chaincli query register get-network-ids --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

***





<a name="sds"/>

## SDS Module

<a name="sds_tx"/>  

### Transactions:

<a name="sds_file_upload_tx"/>

#### SDS File Upload Transaction Command: 

Create and sign a file upload transaction.

````go
stratos-chaincli tx sds upload [from_address] [file_hash]
````

- params: 
  1. from_address: from whom is this message sent, in the format of address. *from_address* is also the message signer.
  2. file_hash: the hash of file.

Example:

````go
stratos-chaincli tx sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="sds_prepay_tx"/> 

#### SDS Prepay Transaction Command: 

Create and sign a prepay transaction.

````go
stratos-chaincli tx sds prepay [from_address] [coins]
````

- params: 
  1. from_address: from whom is this message sent, in the format of address. *from_address* is also the message signer.
  2. coins: the amount of tokens being sent as a prepayment in this transaction.

Example:

````go
stratos-chaincli tx sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 100ustos --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="sds_qu"/> 

#### Queries:

<a name="sds_upload_qu"/>

#### SDS Upload Query Command: 

Query uploaded file's hash by sender addr, optionally restrict to rewards from a single validator.



````go
stratos-chaincli tx query sds upload [sender_addr]
````

- params: 
  1. sender_addr: the sender address of prepay transaction.

Example:

````go
stratos-chaincli tx query sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="sds_prepay_qu"/>

#### SDS Prepay Query Command: 

Query uploaded file's hash by sender addr, optionally restrict to rewards from a single validator.



```go
stratos-chaincli query sds prepay [sender_addr]
```

- params: 

  1. sender_addr: the sender address of prepay transaction.

  

Example:

```go
stratos-chaincli query sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

***

<a name="upgrade"/>

## Upgrade Module

<a name="upgrade_tx"/>

### Upgrade Transactions:

<a name="upgrade_software_upgrade_tx"/>

#### Upgrade Software Upgrade Transaction Command: 

Submit a software upgrade along with an initial deposit. This is a child command of GOV submit-proposal command.

````go
stratos-chaincli tx gov submit-proposal software-upgrade [name] (--upgrade-height [height] | --upgrade-time [time]) (--info [info])
````

- params: 
  1. name:  the name of software
- flags: 
  1. title: title of proposal.
  2. description: description of proposal.
  3. upgrade-height: a future height at which the upgrade must happen (not to be used together with --upgrade-time)
  4. upgrade-time: a future time at which the upgrade must happen (not to be used together with --upgrade-height)
  5. deposit: deposit of proposal
  6. info: Optional info for the planned upgrade such as commit hash, etc.


Example:

````go
stratos-chaincli tx gov submit-proposal software-upgrade "stratos_upgrade_1" --upgrade-height=3500 --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --description="test1" --title="test1" --deposit=100000ustos --info="testinfo" --broadcast-mode=sync
````


<a name="upgrade_cancel_software_upgrade_tx"/>

#### Upgrade Cancel-Software-Upgrade Transaction Command: 

Cancel a software upgrade along with an initial deposit.

````go
stratos-chaincli tx gov submit-proposal cancel-software-upgrade [flags]
````

- flags: 
  1. title: title of proposal.
  2. description: description of proposal.
  3. deposit: deposit of proposal

Example:

````go
stratos-chaincli tx gov submit-proposal cancel-software-upgrade "stratos_upgrade_1" --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --title="test1" --deposit=100000ustos --description="test1" --broadcast-mode=sync
````

<a name="upgrade_qu"/>

### Upgrade  Queries:

<a name="upgrade_plan_qu"/>

#### Upgrade Plan Query Command: 

Gets the currently scheduled upgrade plan, if one exists.

````go
stratos-chaincli query upgrade plan
````

Example:

````go
stratos-chaincli query upgrade plan --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="upgrade_applied_qu"/>

#### Upgrade Applied Query Command: 

If upgrade-name was previously executed on the chain, this returns the header for the block at which it was applied. This helps a client determine which binary was valid over a given range of blocks, as well as more context to understand past migrations.

````go
stratos-chaincli query upgrade applied [upgrade-name]
````

- params: 
  ​  1. upgrade-name: the name of software

Example:

````go
stratos-chaincli query upgrade applied "stratos_upgrade_1" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````













<a name="transfer"/>

#### Transfer Transaction:
 
Create and sign a send tx.

<a name="transfer_tx"/>

#### Transaction command: 

```go
stratos-chaincli tx send <from_key_or_address> <to_address> <amount>
```

-  transaction prefix: stratos-chaincli tx

- command: send 

- parameters: 
    1. *from_key_or_address*: the key or address of the sender.
    2. *to_address*: the address of receiver.
    3. *amount*: the amount of coins from a sender to a receiver.
    
Example:

````go
stratos-chaincli tx send st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw  st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 100stos --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````


***

<a name="selfstaking"/>

#### Node self-staking Transaction:
 
<a name="selfstaking_tx"/>

#### Transaction command: 

```go
./stratos-chaind gentx [flags]
```

-  transaction prefix: stratos-chaincli 

- command: gentx

- flags (required): 
    1. *name*: the node name for self-staking.
    2. *ip*: the IP address exposed.
    3. *amount*: the amount of coins for self-staking.
    4. *output-document*: the path to save the output json file.
    
Example:

````go
stratos-chaind gentx --home node0/stratos-chaind --keyring-backend test --name user0 --ip 192.168.11.2 --output-document gentxs/node0.json --home-client node0/stratos-chaincli --amount 100000000stos
````

***

<a name="withdrawrewards"/>

### WithdrawRewards transactions

<a name="withdrawrewards_txs"/>

#### Transaction commands: 

<a name="withdrawrewards_tx"/>

#### WithdrawRewards transaction: 

Withdraw rewards from a given delegation address, and optionally withdraw validator commission if the delegation address given is a validator operator.

```go
stratos-chaincli tx distribution withdraw-rewards <validator-addr>"
```

-  transaction prefix: stratos-chaincli tx

- module prefix: distribution

- command: withdraw-rewards

- parameters: 
  1. *validator-addr*: the validator address.
    
Example:

````go
stratos-chaincli tx distribution withdraw-rewards st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --from mykey --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
or
stratos-chaincli tx distribution withdraw-rewards st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --from mykey --commission --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync

````

<a name="withdrawrewardsall_tx"/>

#### WithdrawRewardsAll transaction: 

Withdraw all delegations rewards for a delegator.	

```go
stratos-chaincli tx distribution withdraw-all-rewards
```

-  transaction prefix: stratos-chaincli tx

- module prefix: distribution

- command: withdraw-all-rewards


Example:

````go
stratos-chaincli tx distribution withdraw-all-rewards --from mykey --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
<a name="withdrawrewardsall_api"/>

#### Transaction API:

POST: http://localhost:1317/pot/volume/report

Body(in Json format)








***

<a name="delegate"/>

### Delegate transactions

Delegate liquid tokens to a validator.


<a name="delegate_txs"/>

#### Transaction commands: 

<a name="delegate_tx"/>

#### Delegate transaction: 

Delegate an amount of liquid coins to a validator from your wallet.	

```go
stratos-chaincli tx staking delegate <validator-addr> <amount>
```

-  transaction prefix: stratos-chaincli tx

- module prefix: staking 

- command: delegate

- parameters: 
  1. *validator-addr*: the validator address.
  2. *amount*: the amount of liquid coins to a validator.
   
Example:

````go
stratos-chaincli tx staking delegate st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw 1000stos --from mykey --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="redelegate_tx"/>

#### Redelegate transaction: 

Redelegate an amount of illiquid staking tokens from one validator to another.	

```go
stratos-chaincli tx staking redelegate <src-validator-addr> <dst-validator-addr> <amount>
```

-  transaction prefix: stratos-chaincli tx

- module prefix: staking 

- command: redelegate

- parameters: 
  1. *src-validator-addr*: the source validator address.
  2. *dst-validator-addr*: the destination validator address.
  3. *amount*: the amount of liquid coins to a validator.
  
Example:

````go
stratos-chaincli tx staking redelegate st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 100stos --from mykey --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="delegate_qu"/>

##### Query Commands:


<a name="delegate_qu_single"/>

##### Delegation Query:

Query a delegation based on address and validator address

```go
stratos-chaincli query staking delegation <delegator-addr> <validator-addr>
```

- query  prefix: stratos-chaincli query

- module prefix: staking

- command: delegation

- parameters: 
  1. *delegator-addr*: the delegator address.
  2. *validator-addr*: the validator address.

Example:

```go
stratos-chaincli query staking delegation st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3
```

<a name="delegate_qu_all"/>

##### Delegations Query:

Query delegations for an individual delegator on all validators.

```go
stratos-chaincli query staking delegations <delegator-addr>
```

- query  prefix: stratos-chaincli query

- module prefix: staking

- command: delegations

- parameters: 
  1. *delegator-addr*: the delegator address.

Example:

```go
stratos-chaincli query staking delegations st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw
```

<a name="delegation_api"/>

#### Transaction API:

POST: http://localhost:1317/pot/volume/report

Body(in Json format)


  




  

***

<a name="pot"/>

### Proof of Traffic(PoT) Module

PoT report transaction  triggers the distribution of rewards and the detail report is stored on SDS with a reference hash in the report msg.


<a name="pot_tx"/>

#### Transaction commands: 

Create and sign a PoT report	

````go
stratos-chaincli tx pot report <from> <epoch> <report_reference> <nodes_volume>
````

-  transaction prefix: stratos-chaincli tx

- module prefix: pot

- command: report 

- parameters: 
  1. *from*(required): the PoT report sender, in the format of account address. It is the message signer.
  2. *epoch*(required): the epoch when this PoT message reported, in the format of int64.
  3. *reference*(required): a hash that is used as a reference to this PoT report.
  4. *nodes_volume*(required): a string of list(slice) of KEY-VALUE pairs. The KEY is *node_address* and the VALUE is the proof of traffic(Byte?) of this *node_address*. 
- return: After signing, it returns the details of this transaction including a *txhash*.

Example:

````go
./stratos-chaincli tx pot report --from="st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw" --epoch=11 --reference="760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F" --nodes-volume="[{\"node_address\":\"st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3\",\"node_volume\":\"100\"}]" --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
Return:
````go
{"chain_id":"test-chain-localnet","account_number":"2","sequence":"1","fee":{"amount":[],"gas":"200000"},"msgs":[{"type":"pot/MsgVolumeReport","value":{"nodes_volume":[{"node_address":"st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3","node_volume":"100"}],"reporter":"st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw","report_epoch":"11","report_reference":"760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F"}}],"memo":""}
````

<a name="pot_qu"/>

#### Query commands:

Query a PoT report hash by reporter address

```go
./stratos-chaincli query pot report <reporter>
```

- query  prefix: stratos-chaincli query

- module prefix: pot

- command: report 

- parameters: 
  1. *reporter(required)*: the PoT report sender, in the format of node address. 

- return: the return is the *report_reference* of this transaction. 

Example:

```go
./stratos-chaincli query pot report --reporter-addr=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

Return:

```go
"760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F"
```


<a name="pot_api"/>

#### Transaction API:

POST: http://localhost:1317/pot/volume/report

Body(in Json format)

- [ ] To-do: currently,  this API can only create unsigned transactions. Next, we will create signed transactions and return the transaction hash. 

  

Example:

````go
{   
    "base_req": {
        "from": "st1a8g6wxkvalaaq90gr4dwphmxycwz05wap7k8he",
        "chain_id": "stratoschain"
    },
    "nodes_volume": [{"node_address":"st15pk7yym0psgmcctxck2eh426tdmh0xtjakfm9z","node_volume":"100"}],
    "report_epoch": "22",
    "report_reference": "760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F"
    
}
````

Return:

````go
{
    "type": "cosmos-sdk/StdTx",
    "value": {
        "msg": [
            {
                "type": "pot/MsgVolumeReport",
                "value": {
                    "nodes_volume": [
                        {
                            "node_address": "st15pk7yym0psgmcctxck2eh426tdmh0xtjakfm9z",
                            "node_volume": "100"
                        }
                    ],
                    "reporter": "st1a8g6wxkvalaaq90gr4dwphmxycwz05wap7k8he",
                    "report_epoch": "22",
                    "report_reference": "760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F"
                }
            }
        ],
        "fee": {
            "amount": [],
            "gas": "200000"
        },
        "signatures": null,
        "memo": ""
    }
}
````


***

<a name="sds_upload"/>

### SDS file upload transaction

SDS file upload transaction...

<a name="sds_upload_tx"/>

#### Transaction commands: 

Create and sign a file upload transaction

````go
stratos-chaincli tx sds upload <from_address> <file_hash>
````

- transaction prefix: stratos-chaincli tx

- module prefix: sds

- command: upload

- parameters: 
  1. *from_address*(required): the file upload message sender, in the format of address. *from_address* is also the message signer.
  2. *file_hash*(required): the hash that refers to this file upload transaction.

- return: After signing, it returns the details of this transaction including a *txhash*.

Example:

````go
stratos-chaincli tx sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 c03661732294feb49caf6dc16c7cbb2534986d73
````


<a name="sds_upload_qu"/>

#### Query commands:

Query a sds file upload transaction hash by *sender_addr*

```go
stratos-chaincli query sds upload <sender_addr>
```

- query  prefix: stratos-chaincli query

- module prefix: sds

- command: upload

- parameters: 
  1. *sender_addr*(required): the sender address of this file upload msg which is also the signer of this message.

- return: the return is a  hexadecimal string. When decode it to string, it will be the *file_hash* of this transaction.

Example:

```go
stratos-chaincli query sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4
```

<a name="sds_upload_api"/>

#### Transaction API:

POST: 

Body(in Json format)

- [ ] *To-do*: currently,  this API can only create unsigned transactions. Next, we will create signed transactions and return the transaction hash. 


<a name="sds_prepay"/>  

### SDS prepay transaction

SDS prepay  transaction...

<a name="sds_prepay_tx"/> 

#### Transaction commands: 

Create and sign a prepay transaction

````go
stratos-chaincli tx sds prepay <from_address> <coins>
````

- transaction prefix: stratos-chaincli tx

- module prefix: sds

- command: prepay

- parameters: 
  1. *from_address*(required): from whom is this message sent, in the format of address. *from_address* is also the message signer.
  2. *coins*(required): the amount of coins being sent as a prepayment in this transaction.

- return: After signing, it returns the details of this transaction including a *txhash*.

Example:

````go
stratos-chaincli tx sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 3stos
````

<a name="sds_prepay_qu"/> 

#### Query commands:

Query the balance of prepayment in *volume-pool*

```go
stratos-chaincli query sds prepay <sender_addr>
```

- query  prefix: stratos-chaincli query

- module prefix: sds

- command: prepay 

- parameters: 
  1. *sender_addr*(required): the sender address of this query.

- return: 

Example:

```go
stratos-chaincli query sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4
```

<a name="sds_prepay_api"/> 

#### Transaction API:

POST: 

Body(in Json format)

- [ ] To-do: currently,  this API can only create unsigned transactions. Next, we will create signed transactions and return the transaction hash. 



***
  
<a name="reg_resource"/>

### Register create-resource-node transaction

create a new resource node transaction.

<a name="reg_resource_tx"/>

#### Transaction commands: 

Create and sign a new resource node transaction

````go
stratos-chaincli tx register create-resource-node <from> <pubKey> <amount> <network-id> <node-type> <moniker> [identity] [website][security_contact] [details]
````

- transaction prefix: stratos-chaincli tx

- module prefix: register

- command: create-resource-node

- parameters: 
  1. *from*(required): the sender(owner) address of this message. The *from* is also the message signer.
  2. *pubKey*(required): the Bech32 encoded PubKey of the node. 
  3. *amount*(required): the amount of coins to bond).
  4. *network-id*(required): the network address of the node.
  5. *moniker*(optional): the node's names.
  6. *identity*(optional): the optional identity signature (ex. UPort or Keybase).
  7. *website*(optional): the node's website.
  8. *security_contact*(optional): the node's security contact email.
  9. *details*(optional): the node's details.

Example:

````go
./stratos-chaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=10000000stos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --node-type=7 --moniker=r1 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````

<a name="reg_resource_qu"/>

#### Resource node query commands:

Query resource nodes by network ids

````go
stratos-chaincli query register get-resource-nodes [network-id1;network-id2]
````
- query  prefix: stratos-chaincli query

- module prefix: register

- command: get-resource-nodes 

- parameters: 
  1. *network-addr*: find all resource nodes with this network-address. Multiple network addresses can be added, separated by ";"   

- return: the return is the *resource node(s)* with these network-addresses. 

Example:

```go
./stratos-chaincli query register get-resource-nodes --network-id="sds://resourcenode1;sds://resourcenode9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

return:

```go
'[{"network_address":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeyEd25519","value":"AwQHdG1W5UXxOOzIDlLPkQaNuNQeJUEhRC1tTRIZuMw="},"suspend":false,"status":2,"tokens":"10000000","owner_address":"st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw","description":{"moniker":"r1","identity":"","website":"","security_contact":"","details":""},"node_type":"7: computation/database/storage"}];null'
```


Query resource nodes by node name(s)

````go
stratos-chaincli query register get-resource-nodes [moniker1;moniker2]
````
- query  prefix: stratos-chaincli query

- module prefix: register

- command: get-resource-nodes 

- parameters: 
  1. *moniker*: find all resource nodes with this name. Multiple monikers can be added, separated by ";"   

- return: the return is the *resource node(s)* with these monikers(names). 

Example:

```go
./stratos-chaincli query register get-resource-nodes --moniker="r1;r9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

return:

```go
'[{"network_address":"sds://resourcenode1","pubkey":{"type":"tendermint/PubKeyEd25519","value":"AwQHdG1W5UXxOOzIDlLPkQaNuNQeJUEhRC1tTRIZuMw="},"suspend":false,"status":2,"tokens":"10000000","owner_address":"st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw","description":{"moniker":"r1","identity":"","website":"","security_contact":"","details":""},"node_type":"7: computation/database/storage"}];null'
```

<a name="reg_network_addr_qu"/>

#### Network address query commands:

Query all network addresses of registered nodes

````go
stratos-chaincli query register get-network-addresses --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

- query  prefix: stratos-chaincli query

- module prefix: register

- command: get-network-addresses 

- parameters: No
  
- return: the return is the *resource node(s)* with these network-addresses. 

Example:

```go
./stratos-chaincli query register get-network-addresses --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

return:

```go
'"sds://resourcenode1";"sds://resourcenode2"'
```

<a name="reg_rm_resource"/>

### Register remove-resource-node transaction

Remove a resource node transaction.

<a name="reg_rm_resource_tx"/>

#### Transaction commands: 

Remove a resource node by owner_address

````go
stratos-chaincli tx register remove-resource-node <resource_node_addr> <owner_addr>
````

- transaction prefix: stratos-chaincli tx

- module prefix: register

- command: remove-resource-node

- parameters: 
  1. *resource_node_addr*(required): the address  of the resource node, in the format of Bech32 encoded, that will be removed. 
  2. *owner_addr*(required): the owner address of this resource node to be removed, in the format of Bech32 encoded. The owner is also the signer of this transaction.

Example:

````go
stratos-chaincli tx register remove-resource-node "st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f" "st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3"
````

<a name="reg_indexing"/>

### Register create-indexing-node transaction

Create a new indexing node transaction.

<a name="reg_indexing_tx"/>

#### Transaction commands: 

Create a new indexing node transaction

````go
stratos-chaincli tx register create-indexing-node <from> <pubKey> <amount> <network-id> <moniker> [identity] [website][security_contact] [details]
````

- transaction prefix: stratos-chaincli tx

- module prefix: register

- command: create-indexing-node

- parameters: 
  1. *from*(required): the sender address of this message. The *from* is also the message signer.
  2. *pubKey*(required): the Bech32 encoded PubKey of the node. 
  3. *amount*(required): the amount of coins to bond).
  4. *network-id*(required): the network address of the node.
  5. *moniker*(optional): the node's names.
  6. *identity*(optional): the optional identity signature (ex. UPort or Keybase).
  7. *website*(optional): the node's website.
  8. *security_contact*(optional): the node's security contact email.
  9. *details*(optional): the node's details.

Example:

````go
./stratos-chaincli tx register create-indexing-node --network-id="sds://resourcenode2" --amount=10000000stos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --moniker=r2 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````

<a name="reg_indexing_qu"/>

#### Indexing node query commands:

Query indexing nodes by network address(es)

````go
./stratos-chaincli query register get-indexing-nodes [network-addr]
````
- query  prefix: stratos-chaincli query

- module prefix: register

- command: get-indexing-nodes 

- parameters: 
  1. *network-addr*: find all indexing nodes with this network-address. Multiple network addresses can be added, separated by ";"   

- return: the return is the *indexing node(s)* with these network-addresses. 

Example:

```go
./stratos-chaincli query register get-indexing-nodes --network-addr="sds://resourcenode2" --home=node0/stratos-chaincli --chain-id=test-chain-localnetnet
```

return:

```go
'[{"network_address":"sds://resourcenode2","pubkey":{"type":"tendermint/PubKeyEd25519","value":"AwQHdG1W5UXxOOzIDlLPkQaNuNQeJUEhRC1tTRIZuMw="},"suspend":false,"status":2,"tokens":"10000000","owner_address":"st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw","description":{"moniker":"r2","identity":"","website":"","security_contact":"","details":""}}]'
```

Query resource nodes by node name(s)

````go
stratos-chaincli query register get-indexing-nodes [moniker]
````
- query  prefix: stratos-chaincli query

- module prefix: register

- command: get-indexing-nodes 

- parameters: 
  1. *moniker*: find all indexing nodes with this name. Multiple monikers can be added, separated by ";"   

- return: the return is the *indexing node(s)* with these monikers(names). 

Example:

```go
./stratos-chaincli query register get-resource-nodes --moniker="r2" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```

return:

```go
'[{"network_address":"sds://resourcenode2","pubkey":{"type":"tendermint/PubKeyEd25519","value":"AwQHdG1W5UXxOOzIDlLPkQaNuNQeJUEhRC1tTRIZuMw="},"suspend":false,"status":2,"tokens":"10000000","owner_address":"st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw","description":{"moniker":"r2","identity":"","website":"","security_contact":"","details":""}}]'
```

<a name="reg_rm_indexing"/>

### Register remove-indexing-node transaction

Remove an indexing node transaction.

<a name="reg_rm_indexing_tx"/>

#### Transaction commands: 

Remove an indexing node by owner_address.

````go
stratos-chaincli tx register remove-indexing-node <indexing_node_addr> <owner_addr>
````

- transaction prefix: stratos-chaincli tx

- module prefix: register

- command: remove-indexing-node

- parameters: 
  1. *indexing_node_addr*(required): the address  of the indexing node that will be removed. 
  2. *owner_addr*(required): the owner address of this indexing node to be removed. The owner is also the signer of this transaction.


Example:

````go
stratos-chaincli tx register remove-indexing-node st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3
````


