stratos block testnet genesis and config

# Prepare environment to run node

## 0. Create user account(optional)
To create a separated and more secure environment, it is recommended to create a separated user account to run node.
```
sudo adduser stratos --home /home/stratos
```
Once `user` is created, login the system using *stratos* account and proceed with installation steps in context of that user

## 1. Download release binary files

### Get stchaind & stchaincli binary files
```bash
cd $HOME
wget https://github.com/stratosnet/stratos-chain/releases/download/v0.5.0/stchaincli
wget https://github.com/stratosnet/stratos-chain/releases/download/v0.5.0/stchaind
```

> These binary files are built using linux amd64, so if you are preparing run a node on different kernel, please follow step 1.1 to build binaries for your machine
> 
> For ease of use, we recommend you save these files in your `$HOME` folder. If you are not sure what is your `$HOME` folder, in terminal, use `echo $HOME` to check.   In the following instruction, we suppose you have entered the `$HOME` folder(use `cd $HOME`)

In Linux:
```shell
$ echo $HOME
/home/<your login name>
```

In Mac:
```shell
$ echo $HOME
/Users/<your login name>
```

### Check the granularity
```bash
md5sum stchain*

## expect output 
## aded93fa2f1f4816375dcb425ec4ce42 stchaincli
## 2d79092bd2096baa82879edc64c17294 stchaind
```

### Add execute permission for the binary downloaded
```bash
chmod +x stchaincli
chmod +x stchaind
```

## 1.1 Compile the binary with source code
### Make sure you have Go 1.16+ installed ([link](https://golang.org/doc/install)).

```bash
git clone https://github.com/stratosnet/stratos-chain.git
cd stratos-chain
git checkout v0.5.0
make build
```
The binary files `stchaincli` and `stchaind` can be found in `build` folder. Then, move these two binary files to `$HOME`

```shell
mv build/stchaincli ./
mv build/stchaind ./
```

### Install the binary to `$GOPATH/bin`
```bash
make install
```

## 2. Get the genesis and config file
### Initialize the node
```bash
./stchaind init "<node name you prefer>"

# ignore the output since you need to download the genesis file 
```

### Download  genesis and config files
```bash
wget https://raw.githubusercontent.com/stratosnet/stratos-chain-testnet/main/genesis.json
wget https://raw.githubusercontent.com/stratosnet/stratos-chain-testnet/main/config.toml
```

### Change `moniker`
In `config.toml` file, at Line #16, there is a “moniker” field. Change it to any name you like. It’s your node name on the network. 
```bash
# A custom human readable name for this node
moniker = "<node name you prefer>"
```

### Move the `config.toml` and `genesis.json` files to `.stchaind/config/` folder
```bash
mv config.toml .stchaind/config/
mv genesis.json .stchaind/config/
```
Now, you finished Stratos-chain configurations. Your `$HOME` folder should include the following directories and files.

```shell
.
├── ...
├── stchaincli
├── .stchaind
│   ├── config
│   │   ├── addrbook.json
│   │   ├── app.toml
│   │   ├── config.toml
│   │   ├── genesis.json
│   │   ├── node_key.json
│   │   └── priv_validator_key.json
│   └── data
│       └── priv_validator_state.json 
├── stchaind
├── ...
```
> By default, the two binary executable files `stchaincli` and `stchaind` as well as the directory `.stchaind` have been saved or created in the `$HOME` folder. The `.stchaind` folder contains the node's configurations and data.

## 3. Run the node

```bash
./stchaind start 
```
After this, the node will try to catch up with the blockchain to the latest block.

You can run the node in background
```bash
./stchaind start 2>&1 >> chain.log &
```
# Operations
Once the node finishes catch-up, you can operate your node for various transactions(tx) and queries.  You can find all the documents：
* [How to Become a Validator](https://github.com/stratosnet/stratos-chain/wiki/How-to-Become-a-Validator)
* [Stratos-chain 'stchaincli' Commands(Part1)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaincli%60-Commands(Part1))
* [Stratos-chain 'stchaincli' Commands(Part2)](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaincli%60-Commands(Part2))
* [Stratos-chain 'stchaind' Commands](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-%60stchaind%60-Commands)
* [Stratos-chain REST APIs](https://github.com/stratosnet/stratos-chain/wiki/Stratos-Chain-REST-APIs)

In the following, we just list some of commonly-use operations.
## Create an account

```bash
./stchaincli keys add --hd-path "m/44'/606'/0'/0/0" --keyring-backend test  <your wallet name>
```
Example
```bash
./stchaincli keys add --hd-path "m/44'/606'/0'/0/0" --keyring-backend test  wallet1
```
> After executed the above command, a `.stchaincli` will be created in your `$HOME` folder. The `.stchaincli` contains your wallet information with its address. It looks like:

```shell
.
└── keyring-test-cosmos
    ├── st1jvf660xagmzuzyqyqu3w27sj0ragn7qetnwmyr.address
    └── wallet1.info
```

## Faucet
### `Faucet` service
Faucet will be available at https://faucet-test.thestratos.org/ to get test tokens

```bash
curl -X POST https://faucet-test.thestratos.org/faucet/<your wallet address>
```

> * 1 stos = 1000000000 ustos
> * By default, faucet will send 100stos(100,000,000,000ustos) to the given wallet address 
> * maximum 3 faucet requests to arbitrary wallet address from a single IP within an hour
> * maximum 1 faucet request to a fixed wallet address within an hour

### Check balance 
> You need to wait for your node catching up with the network

```bash
./stchaincli query account <your wallet address>
```

### Check node status
```bash
./stchaincli status
```

## Your first tx - `send` transaction

```bash
./stchaincli tx send <from address> <to address> <amount> --keyring-backend=<keyring's backend> --chain-id=<current chain-id>
```

```bash
$ ./stchaincli tx send st1qzx8na3ujlaxstgcyguudaecr6mpsemflhhzua st1jvf660xagmzuzyqyqu3w27sj0ragn7qetnwmyr 100000000000ustos --keyring-backend=test --chain-id=stratos-testnet-3 --gas=auto

# then input y for the pop up to confirm send
```
> The above command will send 1000000ustos from st1kuhyf59qvukk8r5manky062d6c66utvytm7az6 to st1m4f4hnyfhpaeqlcgv7lfhgzjwmrvfeggwnpygz

> * In testing phase, --keyring-backend="test"
> * In testing phase, the current `chain-id` may change when updating. When it is applied, user needs to point out `current chain-id` which can be found on [this page](https://big-dipper-test.thestratos.org/), right next to the search bar at the top of the page.

# Run node as a service
> NOTE: All below steps require *root* privileges

## Create a service file 
Create the `/lib/systemd/system/stratos.service` file with the following content
```
[Unit]
Description=Stratos Chain Node
After=network-online.target

[Service]
User=stratos
Group=stratos
ExecStart=$HOME/stchaind start --home=$HOME/.stchaind
Restart=on-failure
RestartSec=3
LimitNOFILE=8192

[Install]
WantedBy=multi-user.target
```
> Note:
> * If your login user account is not `stratos`, change `User=stratos` to `User=<your login user account>`
> * If your login user group is not `stratos`, change `Group=stratos` to `User=<your login user group>`
> * If the binary file `stchaind` is not saved under the folder `$HOME`, or the folder that holds your node info is not created under the folder `$HOME`, change `ExecStart=$HOME/stchaind start --home=$HOME/.stchaind` to `ExecStart=<path to the binary file 'stchaind'> start --home=<path to the folder '.stchaind'>`


## Start service
```
systemctl daemon-reload
systemctl enable stratos.service
systemctl start stratos.service
```

## Check if service is running as expected
```
systemctl status stratos.service
```

## Check the node log
```
journalctl -u stratos.service -f 
# exit with ctrl+c
```
