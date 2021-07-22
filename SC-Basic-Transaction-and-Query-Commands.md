## Overview

Stratos-chain basic transactions and queries can be classified by the following modules

#### [`bank`](#bank) 
* transaction: [`send`](#bank_transfer_tx)

#### [`distribution`](#distribution)
* transactions: [`withdraw-rewards`](#distribution_withdraw_rewards_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`withdraw-all-rewards`](#distribution_withdraw_all_rewards_tx)

#### [`genutil`](#genutil)
* transaction: [`gentx`](#genutil_node_self_staking_tx)(`node self-delegation`)

#### [`gov`](#gov)
* transactions: [`submit-proposal`](#gov_submitproposal_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposit`](#gov_deposit_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`vote`](#gov_vote_tx)
* queries: [`proposal`](#gov_single_proposal_qu)(`single proposal query`)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`proposals`](#gov_proposals_qu)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`vote`](#gov_single_vote_qu)(`single vote query`)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`votes`](#gov_votes_qu)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposit`](#gov_single_deposit_qu)(`single deposit query`)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`deposits`](#gov_deposits_qu)

#### [`params`](#params)

* transaction: [`param-change`](#params_param-change_tx)

#### [`proof of traffic(pot)`](#pot)

* transaction: [`report`](#pot_volume_report_tx)
* query: [`report`](#pot_report_hash_qu)

#### [`register`](#register)
* transactions: [`create-resource-node`](#register_create_resource_node_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`remove-resource-node`](#register_remove_resource_node_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`create-indexing-node`](#register_create_indexing_node_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`remove-indexing-node`](#register_remove_indexing_node_tx)
* queries: [`get-resource-nodes`](#register_get_resource_nodes_qu)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`get-indexing-nodes`](#register_get_indexing_nodes_qu) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`get-network-ids`](#register_get_network_ids_qu)

#### [sds](#sds)
* transactions: [`upload`](#sds_file_upload_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`prepay`](#sds_prepay_tx)
* queries: [`upload`](#sds_upload_qu)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`prepay`](#sds_prepay_qu)

#### [`staking`](#staking)
* transactions: [`delegate`](#staking_delegate_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`redelegate`](#staking_redelegate_tx)
* queries: [`delegation`](#staking_single_delegation_qu)(`single delegation query`)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`delegations`](#staking_delegations_qu)

#### [`upgrade`](#upgrade)
* transactions: [`software-upgrade`](#upgrade_software_upgrade_tx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`cancel-software-upgrade`](#upgrade_cancel_software_upgrade_tx)
* queries: [`plan`](#upgrade_plan_qu)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[`applied`](#upgrade_applied_qu)

***

<a name="bank"/>

## The `bank` Module

<a name="bank_tx"/>

### Transactions

<a name="bank_transfer_tx"/>

<details>
  <summary>#### [`send`](bank_transfer_tx)</summary>
  
Create and sign a `send` transaction.

````go
stratos-chaincli tx send <from_key_or_address> <to_address> <amount>
````
<a name="bank_transfer_tx_params"/>

  [`from_key_or_address`](#bank_transfer_tx_params): key or address of the sender

  [`to_address`](#bank_transfer_tx_params): address of the receiver, in the format of Bech32 encoded

  [`amount`](#bank_transfer_tx_params): amount of coins from a sender to a receiver

Example:

````go
stratos-chaincli tx send st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw  st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 100ustos --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
***
</details>

#### [`send`](bank_transfer_tx)

Create and sign a `send` transaction.

````go
stratos-chaincli tx send <from_key_or_address> <to_address> <amount>
````
<a name="bank_transfer_tx_params"/>

  [`from_key_or_address`](#bank_transfer_tx_params): key or address of the sender

  [`to_address`](#bank_transfer_tx_params): address of the receiver, in the format of Bech32 encoded

  [`amount`](#bank_transfer_tx_params): amount of coins from a sender to a receiver

Example:

````go
stratos-chaincli tx send st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw  st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 100ustos --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
***

<a name="distribution"/>

## The `distribution` Module

<a name="distribution_tx"/>

### Transactions

<a name="distribution_withdraw_rewards_tx"/>

#### [`withdraw-rewards`](#distribution_withdraw_rewards_tx)

Withdraw rewards from a given delegation address and optionally withdraw validator's commission if the delegation address given is a validator operator.

````go
stratos-chaincli tx distribution withdraw-rewards <validator-addr> <from>
````

<a name="distribution_withdraw_rewards_tx_params"/>

[`validator-addr`](#distribution_withdraw_rewards_tx_params): the validator address, in the format of Bech32 encoded

[`from`](#distribution_withdraw_rewards_tx_params): the sender address, in the format of Bech32 encoded 

 Example:

````go
stratos-chaincli tx distribution withdraw-rewards st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --from st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
or
stratos-chaincli tx distribution withdraw-rewards st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --from st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 --commission --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="distribution_withdraw_all_rewards_tx"/>

#### [`withdraw-all-rewards`](#distribution_withdraw_all_rewards_tx) 

Withdraw all delegation rewards for a delegator.	

```go
stratos-chaincli tx distribution withdraw-all-rewards <from>
```

<a name="distribution_withdraw_all_rewards_tx_params"/>

[`from`](#distribution_withdraw_all_rewards_tx_params): the sender address, in the format of Bech32 encoded

Example:

````go
stratos-chaincli tx distribution withdraw-all-rewards --from st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
***

<a name="genutil"/>

## The `genutil` Module

<a name="genutil_tx"/>

### Transactions

<a name="genutil_node_self_staking_tx"/>

#### [`gentx`](#genutil_node_self_staking_tx)

Generate a genesis transaction carrying a self delegation.

````go
stratos-chaincli gentx <flags>
````
 <a name="genutil_node_self_staking_tx_params"/>

  [`name`](#genutil_node_self_staking_tx_params): the node name for self-staking

  [`ip`](#genutil_node_self_staking_tx_params): the IP address exposed

  [`amount`](#genutil_node_self_staking_tx_params): the amount of coins for self-staking

  [`output-document`](#genutil_node_self_staking_tx_params): the path to save the output JSON file

Example:

````go
stratos-chaind gentx --name user0 --ip 192.168.11.2 --output-document gentxs/node0.json --amount 100000000ustos
--home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
***

<a name="gov"/>

## The `governance(gov)` Module

<a name="gov_tx"/>

### Transactions

<a name="gov_submitproposal_tx"/>

#### [`submit-proposal`](#gov_submitproposal_tx) 

Submit a proposal along with an initial deposit. Proposal title, description, type and deposit can be given directly or through a proposal JSON file.	

````go
stratos-chaincli tx gov submit-proposal <from> <flags>
````
<a name="gov_submitproposal_tx_params"/>

[`title`](#gov_submitproposal_tx_params): title of the proposal

[`description`](#gov_submitproposal_tx_params): description of the proposal

[`type`](#gov_submitproposal_tx_params): type of the proposal, including "text/parameter_change/software_upgrade"

[`deposit`](#gov_submitproposal_tx_params): deposit(coins) of the proposal

[`proposal`](#gov_submitproposal_tx_params): the proposal JSON file path (if this path is given, other proposal flags are ignored)

[`from`](#gov_submitproposal_tx_params): the sender address, in the format of Bech32 encoded
 
Example:

````go
stratos-chaincli tx gov submit-proposal --title="test1" --description="test1" --type="text" --deposit=1000000ustos --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
or: 
````go
stratos-chaincli tx gov submit-proposal --proposal="path/to/proposal.json" --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync

# Where `proposal.json` contains

```json
{
  "title": "test1",
  "description": "test1",
  "type": "test",
  "deposit": "1000000ustos"
}
````

<a name="gov_deposit_tx"/>

#### [`deposit`](#gov_deposit_tx) 

Deposit tokens for an active proposal.	

````go
stratos-chaincli tx gov deposit <proposal-id> <deposit> <from>
````
<a name="gov_deposit_tx_params"/>

[`proposal-id`](#gov_deposit_tx_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet".

[`deposit`](#gov_deposit_tx_params): deposit(coins) of the proposal

[`from`](#gov_deposit_tx_params): the sender address, in the format of Bech32 encoded

Example:

````go
stratos-chaincli tx gov deposit 1 100000ustos --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="gov_vote_tx"/>

#### [`vote`](#gov_vote_tx)

Vote for an active proposal, options include `yes`/`no`/`no_with_veto`/`abstain`.

````go
stratos-chaincli tx gov vote <proposal-id> <option> <from>
````
 <a name="gov_vote_tx_params"/>

[`proposal-id`](#gov_vote_tx_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

[`option`](#gov_vote_tx_params): `yes`/`no`/`no_with_veto`/`abstain`

[`from`](#gov_deposit_tx_params): the sender address, in the format of Bech32 encoded

Example:

````go
stratos-chaincli tx gov vote 1 yes --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
<a name="gov_qu"/>

### Queries

<a name="gov_single_proposal_qu"/>

#### [`proposal`](#gov_single_proposal_qu)

Query details of a single proposal.

````go
stratos-chaincli query gov proposal <proposal-id>
````
<a name="gov_single_proposal_qu_params"/>

[`proposal-id`](#gov_single_proposal_qu_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"
 
Example:

````go
stratos-chaincli query gov proposal 1 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_proposals_qu"/>

#### [`proposals`](#gov_proposals_qu)

Query details of all proposals with optional filters(flags).

````go
stratos-chaincli query gov proposals [flags]
````
<a name="gov_proposals_qu_params"/>

[`depositor`](#gov_proposals_qu_params): filter by proposals deposited on by depositor

[`voter`](#gov_proposals_qu_params): filter by proposals voted on by voter

[`status`](#gov_proposals_qu_params): filter by proposal status, the status is one of "deposit_period/voting_period/passed/rejected"

[`page`](#gov_proposals_qu_params): pagination page of proposals to query for

[`limit`](#gov_proposals_qu_params): pagination limit of proposals to query for
 
Example:

````go
stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --depositor st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --voter st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --page=1 --limit=100 --home=node0/stratos-chaincli --chain-id=test-chain-localnet

stratos-chaincli query gov proposals --status passed --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_single_vote_qu"/>

#### [`vote`](#gov_single_vote_qu) 

Query details for a single vote on a proposal given its identifier.

````go
stratos-chaincli query gov vote <proposal-id> <voter-addr>
````
 <a name="gov_single_vote_qu_params"/>

[`proposal-id`](#gov_single_vote_qu_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

[`voter-addr`](#gov_single_vote_qu_params): the address of voter, in the format of Bech32 encoded
   
Example:

````go
stratos-chaincli query gov vote 1 st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_votes_qu"/>

#### [`votes`](#gov_votes_qu) 

Query vote details for a single proposal by its identifier.

````go
stratos-chaincli query gov votes <proposal-id> [flags]
````
<a name="gov_votes_qu_params"/>

[`proposal-id`](#gov_votes_qu_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

[`page`](#gov_votes_qu_params): pagination page of proposals to query for

[`limit`](#gov_votes_qu_params): pagination limit of proposals to query for
   
Example:

````go
stratos-chaincli query gov votes 1 --page=2 --limit=100 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_single_deposit_qu"/>

#### [`deposit`](#gov_single_deposit_qu) 

Query details for a single proposal deposit on a proposal by its identifier.

````go
stratos-chaincli query gov deposit <proposal-id> <depositer-addr>
````

<a name="gov_single_deposit_qu_params"/>

[`proposal-id`](#gov_single_deposit_qu_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

[`depositer-addr`](#gov_single_deposit_qu_params): the address of depositor, in the format of Bech32 encoded.

Example:

````go
stratos-chaincli query gov deposit 1 st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg  --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="gov_deposits_qu"/>

#### [`deposits`](#gov_deposits_qu) 

Query details for all deposits on a proposal.

````go
stratos-chaincli query gov deposits <proposal-id>
````
<a name="gov_deposits_qu_params"/>

[`proposal-id`](#gov_deposits_qu_params): the proposal identity which can be found by running the query "stratos-chaincli query gov proposals --home=node0/stratos-chaincli --chain-id=test-chain-localnet"

Example:

````go
stratos-chaincli query gov deposits 1 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

***

<a name="pot"/>

### The `proof of traffic(pot)` Module

<a name="pot_tx"/>

### Transactions

<a name="pot_volume_report_tx"/>

#### [`report`](#pot_volume_report_tx)

Create and sign a `pot` volume report.

````go
stratos-chaincli tx pot report <from> <epoch> <report_reference> <nodes_volume>
````
<a name="pot_volume_report_tx_params"/>

[`from`](#pot_volume_report_tx_params): sender of a `pot` volume report, in the format of Bech32 encoded

[`epoch`](#pot_volume_report_tx_params): block epoch when this PoT volume report message sent, in the format of int64

[`reference`](#pot_volume_report_tx_params): hash used as reference to this PoT volume report

[`nodes_volume`](#pot_volume_report_tx_params): a list of KEY-VALUE pairs in JSON format. The KEY is *node_address* and the VALUE is the proof of traffic(uoz) on this *node_address*

Example:

````go
stratos-chaincli tx pot report --from="st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw" --epoch=11 --reference="760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F" --nodes-volume="[{\"node_address\":\"st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3\",\"node_volume\":\"100\"}]" --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="pot_qu"/>

### Queries

<a name="pot_report_hash_qu"/>

#### [`report`](#pot_report_hash_qu)

Query the hash of a `pot` volume report by the reporter(sender) address.

````go
stratos-chaincli query pot report <reporter-addr>
````
<a name="pot_report_hash_qu_params"/>

[`reporter-addr`](#pot_report_hash_qu_params): the `pot` report sender, in the format of node address

Example:

````go
stratos-chaincli query pot report --reporter-addr=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

***

<a name="register"/>

## The `register` Module

<a name="register_tx"/>  

### Transaction

<a name="register_create_resource_node_tx"/>

#### [`create-resource-node`](#register_create_resource_node_tx) 

Create and sign a new resource node.

````go
stratos-chaincli tx register create-resource-node <from> <pubKey> <amount> <network-id> <node-type> <moniker> [identity] [website][security_contact] [details]
````
<a name="register_create_resource_node_tx_params"/>

[`from`](#register_create_resource_node_tx_params): the sender address

[`pubKey`](#register_create_resource_node_tx_params): the Bech32 encoded PubKey of the node

[`amount`](#register_create_resource_node_tx_params): amount of coins to bond

[`network-id`](#register_create_resource_node_tx_params): network id of the node

[`moniker`](#register_create_resource_node_tx_params): the node's name

[`identity`](#register_create_resource_node_tx_params): the optional identity signature (ex. UPort or Keybase)

[`website`](#register_create_resource_node_tx_params): the optional node's website

[`security_contact`](#register_create_resource_node_tx_params): the optional node's security contact email

[`details`](#register_create_resource_node_tx_params): the optional node's details

[`node-type`](#register_create_resource_node_tx_params): the value of node-type is determined by the three node types(`storage`, `database`, and `computation`) and their arbitrary combinations

      1:  computation
      	
      2:  database
      	
      3:  computation/database
      	
      4:  storage
      	
      5:  computatio`/storage
      	
      6:  database/storage
      	
      7:  computation/database/storage

Example:

````go
stratos-chaincli tx register create-resource-node --network-id="sds://resourcenode1" --amount=10000000ustos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --node-type=7 --moniker=r1 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync

````

<a name="register_remove_resource_node_tx"/>

#### [`remove-resource-node`](#register_remove_resource_node_tx) 

Remove an existing resource node transaction.

````go
stratos-chaincli tx register remove-resource-node <resource_node_addr> <owner_addr>

````
 <a name="register_remove_resource_node_tx_params"/>

  > [`resource_node_addr`](#register_remove_resource_node_tx_params): address of the resource node to be removed, in the format of Bech32 encoded

  > [`owner_addr`](#register_remove_resource_node_tx_params): owner address of this resource node to be removed, in the format of Bech32 encoded

Example:

````go
stratos-chaincli tx register remove-resource-node "st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f" "st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3"
 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````
<a name="register_create_indexing_node_tx"/>

#### [`create-indexing-node`](#register_create_indexing_node_tx) 

Create and sing a new indexing node transaction.

````go
stratos-chaincli tx register create-indexing-node <from> <pubKey> <amount> <network-id> <moniker> [identity] [website][security_contact] [details]
````

<a name="register_create_indexing_node_tx_params"/>

[`from`](#register_create_indexing_node_tx_params): the sender address

[`pubKey`](#register_create_indexing_node_tx_params): the Bech32 encoded PubKey of the node

[`amount`](#register_create_indexing_node_tx_params): amount of coins to bond

[`network-id`](#register_create_indexing_node_tx_params): network id of the node

[`moniker`](#register_create_indexing_node_tx_params): the node's name

[`identity`](#register_create_indexing_node_tx_params): the optional identity signature (ex. UPort or Keybase)

[`website`](#register_create_indexing_node_tx_params): the optional node's website

[`security_contact`](#register_create_indexing_node_tx_params): the optional node's security contact email

[`details`](#register_create_indexing_node_tx_params): the optional node's details

Example:

````go
stratos-chaincli tx register create-indexing-node --network-id="sds://resourcenode2" --amount=10000000ustos --pubkey=stpub1addwnpepqf8gwzx32nt7fstqy7k6dlj6a923a80cccz3pkuhmhz7lv7qg00wzvrqzru --from=st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw --moniker=r2 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````

<a name="register_remove_indexing_node_tx"/>

#### [`remove-indexing-node`](#register_remove_indexing_node_tx) 

Remove an existing indexing node transaction.

````go
stratos-chaincli tx register remove-indexing-node <indexing_node_addr> <owner_addr>

````
<a name="register_remove_indexing_node_tx_params"/>

[`indexing_node_addr`](#register_remove_indexing_node_tx_params): the address of the indexing node to be removed, in the format of Bech32 encoded
[`owner_addr`](#register_remove_indexing_node_tx_params): the owner address of this indexing node to be removed, in the format of Bech32 encoded

Example:

````go
stratos-chaincli tx register remove-indexing-node st1pad354wrdxtd62tjakyyhutfgvz7eh006zp56f st14fm8w7jyf2xcxyxxjdvnwlpaecqau0pjdu59d3 --home=node0/stratos-chaincli --keyring-backend=test --chain-id=test-chain-localnet --broadcast-mode=sync
````

<a name="register_qu"/>

### Queries

<a name="register_get_resource_nodes_qu"/>

#### [`get-resource-nodes`](#register_get_resource_nodes_qu) 

Query all resource nodes by network id(s) or name(s).

````go
stratos-chaincli query register get-resource-nodes <network-id1;network-id2 | moniker1;moniker2>
````
<a name="register_get_resource_nodes_qu_params"/>

[`network-id`](#register_get_resource_nodes_qu_params): find all resource nodes by network-id. Multiple network ids can be provided, separated by ";"
[`moniker`](#register_get_resource_nodes_qu_params): find all resource nodes by node name. Multiple monikers can be provided, separated by ";"

Example:

````go
stratos-chaincli query register get-resource-nodes --network-id="sds://resourcenode1;sds://resourcenode9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

or 
stratos-chaincli query register get-resource-nodes --moniker="r1;r9" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="register_get_indexing_nodes_qu"/>

#### [`get-indexing-nodes`](#register_get_indexing_nodes_qu) 

Query all indexing nodes by network id(s) or name(s).

````go
stratos-chaincli query register get-indexing-nodes <network-id1;network-id2 | moniker1;moniker2>
````
<a name="register_get_indexing_nodes_qu_params"/>

[`network-id`](#register_get_indexing_nodes_qu_params): find all indexing nodes with this network-id. Multiple network ids can be provided, separated by ";"
[`moniker`](#register_get_indexing_nodes_qu_params): find all indexing nodes with this name. Multiple monikers can be provided, separated by ";"

Example:

````go
stratos-chaincli query register get-indexing-nodes --network-id="sds://resourcenode2" --home=node0/stratos-chaincli --chain-id=test-chain-localnet

or 
stratos-chaincli query register get-indexing-nodes --moniker="r2" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="register_get_network_ids_qu"/>

#### [`get-network-ids`](#register_get_network_ids_qu) 

Query all network ids of the registered nodes.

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

### Transactions

<a name="sds_file_upload_tx"/>

#### [`upload`](#sds_file_upload_tx) 

Create and sign a file `upload` transaction.

````go
stratos-chaincli tx sds upload <from_address> <file_hash>
````
<a name="sds_file_upload_tx_params"/>

[`from_address`](#sds_file_upload_tx_params): from whom this message is sent, in the format of Bech32 encoded
[`file_hash`](#sds_file_upload_tx_params): hash of the uploaded file

Example:

````go
stratos-chaincli tx sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 760A1FC0B82DD3B0353B59E90388EEA2B73DEECA872955B414EBC99ECD3E3C1F --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="sds_prepay_tx"/> 

#### [`prepay`](#sds_prepay_tx)

Create and sign a `prepay` transaction.

````go
stratos-chaincli tx sds prepay <from_address> <coins>
````
<a name="sds_prepay_tx_params"/> 

[`from_address`](#sds_prepay_tx_params): from whom this message is sent, in the format of Bech32 encoded
[`coins`](#sds_prepay_tx_params): the amount of tokens being sent as a prepayment for this transaction

Example:

````go
stratos-chaincli tx sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 100ustos --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="sds_qu"/> 

### Queries

<a name="sds_upload_qu"/>

#### [`upload`](#sds_upload_qu)

Query the uploaded file's hash by the sender address, optionally restrict to rewards from a single validator.

````go
stratos-chaincli query sds upload <sender_addr>
````
<a name="sds_upload_qu_params"/>

[`sender_addr`](#sds_upload_qu_params): sender address of the prepay transaction, in the format of Bech32 encoded.

Example:

````go
stratos-chaincli query sds upload st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="sds_prepay_qu"/>

#### SDS Prepay Query Command: 

Query prepaid info by sender address, optionally restrict to rewards from a single validator.

```go
stratos-chaincli query sds prepay <sender_addr>
```
<a name="sds_prepay_qu_params"/>

[`sender_addr`](#sds_prepay_qu_params): the sender address of the prepay transaction, in the format of Bech32 encoded
 
Example:

```go
stratos-chaincli query sds prepay st1f0fhpk6epymexhwecyzgwnkwalj6y4lq0rakr4 --home=node0/stratos-chaincli --chain-id=test-chain-localnet
```
***

<a name="staking"/>

### Staking Module

<a name="staking_tx"/>

### Staking Transactions:

<a name="staking_delegate_tx"/>

#### [`delegate`](#staking_delegate_tx)

Delegate liquid tokens to a validator.

````go
stratos-chaincli tx staking delegate <validator-addr> <amount> <from>
````

[`validator-addr`](#staking_delegate_tx_params): the validator address, in the format of Bech32 encoded

[`amount`]: the amount of liquid coins to a validator

[`from`](#register_create_indexing_node_tx_params): the sender address

Example:

````go
stratos-chaincli tx staking delegate st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw 1000ustos --from st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="staking_redelegate_tx"/>

#### [`redelegate`](#staking_redelegate_tx) 

Redelegate an amount of illiquid staking tokens from one validator to another.

````go
stratos-chaincli tx staking redelegate <src-validator-addr> <dst-validator-addr> <amount> <from>
````
<a name="staking_redelegate_tx_params"/>

[`src-validator-addr`](#staking_redelegate_tx_params): source validator address, in the format of Bech32 encoded
[`dst-validator-addr`](#staking_redelegate_tx_params): destination validator address, in the format of Bech32 encoded
[`amount`](#staking_redelegate_tx_params): amount of liquid coins to a validator
[`from`](#register_create_indexing_node_tx_params): the sender address

Example:

````go
stratos-chaincli tx staking redelegate st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 100ustos --from st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3 --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````

<a name="staking_qu"/>

### Queries

<a name="staking_single_delegation_qu"/>

#### [`delegation`](#staking_single_delegation_qu) 

Query a delegation based on delegator address and validator address.

````go
stratos-chaincli query staking delegation <delegator-addr> <validator-addr>
````
<a name="staking_single_delegation_qu_params"/>
 
[`delegator-addr`](#staking_single_delegation_qu_params): the delegator address, in the format of Bech32 encoded
[`validator-addr`](#staking_single_delegation_qu_params): the validator address, in the format of Bech32 encoded

Example:

````go
stratos-chaincli query staking delegation st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw st1lc9sg3wq7guvkqv2d8vd2wycvj9fsspxq6qtg3
````
<a name="staking_delegations_qu"/>

#### [`delegations`](#staking_delegations_qu) 

Query delegations for an individual delegator on all validators.

````go
stratos-chaincli query staking delegations <delegator-addr>
````
<a name="staking_delegations_qu_params"/>

[`delegator-addr`](#staking_delegations_qu_params): the delegator address, in the format of Bech32 encoded
   
Example:

````go
stratos-chaincli query staking delegations st1qr9set2jaayzjjpm9tw4f3n6f5zfu3hef8wtaw
````
***

<a name="upgrade"/>

## The `upgrade` Module

<a name="upgrade_tx"/>

### Transactions

<a name="upgrade_software_upgrade_tx"/>

#### [`software-upgrade`](#upgrade_software_upgrade_tx) 

Submit a software upgrade transaction along with an initial deposit. This is a child command of GOV submit-proposal command.

````go
stratos-chaincli tx gov submit-proposal software-upgrade <name> <upgrade-height | upgrade-time> [info] <from>
````
<a name="upgrade_software_upgrade_tx_params"/>

[`name`](#upgrade_software_upgrade_tx_params):  the name of the software to be updated

[`title`](#upgrade_software_upgrade_tx_params): title of the proposal

[`description`](#upgrade_software_upgrade_tx_params): description of the proposal

[`upgrade-height`](#upgrade_software_upgrade_tx_params): a future block height at which the upgrade must happen (not to be used together with --upgrade-time)

[`upgrade-time`](#upgrade_software_upgrade_tx_params): a future time at which the upgrade must happen (not to be used together with --upgrade-height)

[`deposit`](#upgrade_software_upgrade_tx_params): deposit of the proposal

[`info`](#upgrade_software_upgrade_tx_params): optional info for the planned software upgrade, such as commit hash, etc.

[`from`](#register_create_indexing_node_tx_params): the sender address

Example:

````go
stratos-chaincli tx gov submit-proposal software-upgrade "stratos_upgrade_1" --upgrade-height=3500 --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --description="test1" --title="test1" --deposit=100000ustos --info="testinfo" --broadcast-mode=sync
````

<a name="upgrade_cancel_software_upgrade_tx"/>

#### [`cancel-software-upgrade`](#upgrade_cancel_software_upgrade_tx) 

Cancel a software upgrade transaction along with an initial deposit.

````go
stratos-chaincli tx gov submit-proposal cancel-software-upgrade <flags>
````
<a name="upgrade_cancel_software_upgrade_tx_params"/>

[`title`](#upgrade_cancel_software_upgrade_tx_params): title of the proposal

[`description`](#upgrade_cancel_software_upgrade_tx_params): description of the proposal

[`deposit`](#upgrade_cancel_software_upgrade_tx_params): deposit of the proposal

[`from`](#register_create_indexing_node_tx_params): the sender address

Example:

````go
stratos-chaincli tx gov submit-proposal cancel-software-upgrade "stratos_upgrade_1" --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --title="test1" --deposit=100000ustos --description="test1" --broadcast-mode=sync
````

<a name="upgrade_qu"/>

### Queries

<a name="upgrade_plan_qu"/>

#### [`plan`](#upgrade_plan_qu)

Get the currently scheduled upgrade plan, if one exists.

````go
stratos-chaincli query upgrade plan
````

Example:

````go
stratos-chaincli query upgrade plan --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

<a name="upgrade_applied_qu"/>

#### [`applied`](#upgrade_applied_qu)

If the "upgrade-name" parameter from this command was previously executed on the chain, this query returns the header for the block at which it was applied. This helps a client determine which binary was valid over a given range of blocks, as well as more context to understand past migrations.

````go
stratos-chaincli query upgrade applied <upgrade-name>
````
<a name="upgrade_applied_qu_params"/>

[`upgrade-name`](#upgrade_applied_qu_params): the name of software upgraded

Example:

````go
stratos-chaincli query upgrade applied "stratos_upgrade_1" --home=node0/stratos-chaincli --chain-id=test-chain-localnet
````

***

<a name="params"/>

## The `params` Module

<a name="params_tx"/>

### Transactions

<a name="params_param-change_tx"/>

#### [`param-change`](#params_param-change_tx) 

Submit a parameter-change proposal along with an initial deposit. The details of the proposal must be supplied via a JSON file, such as a "proposal.json" file. For values that contain objects, only non-empty fields will be updated. This is a child command of GOV submit-proposal command.

````go
stratos-chaincli tx gov submit-proposal param-change <path/to/proposal.json> <from>
````
<a name="params_param-change_tx_params"/>

[`proposal-file`](#params_param-change_tx_params):  the path and name of the JSON file which contains proposal details

[`from`](#register_create_indexing_node_tx_params): the sender address

Example:

````go
stratos-chaincli tx gov submit-proposal param-change helpers/paramchanges.json --from=st1y5nj7540xu49tr3zu2gxesdp84gczd38v6k6qg --home=node0/stratos-chaincli --chain-id=test-chain-localnet --keyring-backend=test --broadcast-mode=sync
````
