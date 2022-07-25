# Overview

This document is the second part of `stchaind` commands for Stratos Chain.

## Register Module

### Transactions


#### -[`create-resource-node`](#-create-resource-node)
Create a new resource node
```shell
Usage:
  stchaind tx register create-resource-node [flags]

Flags:
  -a, --account-number uint       The account number of the signing account (offline mode only)
      --amount string             Amount of coins to bond
      --details string            The node's (optional) details
      --dry-run                   ignore the --gas flag and perform a simulation of a transaction, but don't broadcast it
      --fee-account string        Fee account pays fees for the transaction instead of deducting from the signer
      --gas string                gas limit to set per-transaction; set to "auto" to calculate sufficient gas automatically (default 200000)
      --generate-only             Build an unsigned transaction and write it to STDOUT (when enabled, the local Keybase is not accessible)
  -h, --help                      help for create-resource-node
      --identity string           The (optional) identity signature (ex. UPort or Keybase)
      --keyring-dir string        The client Keyring directory; if omitted, the default 'home' directory will be used
      --ledger                    Use a connected Ledger device
      --moniker string            The node's name
      --network-address string    The address of the PP node
      --node-type uint32          The value of node_type is determined by the three node types (storage=4/database=2/computation=1) and their arbitrary combinations.
      --note string               Note to add a description to the transaction (previously --memo)
      --offline                   Offline mode (does not allow any online functionality
  -o, --output string             Output format (text|json) (default "json")
      --pubkey string             The resource node's Protobuf JSON encoded public key
      --security-contact string   The node's (optional) security contact email
  -s, --sequence uint             The sequence number of the signing account (offline mode only)
      --sign-mode string          Choose sign mode (direct|amino-json), this is an advanced feature
      --timeout-height uint       Set a block timeout height to prevent the tx from being committed past a certain height
      --website string            The node's (optional) website
  -y, --yes                       Skip tx broadcasting prompt confirmation


  In testing phase, --keyring-backend="test"
```

