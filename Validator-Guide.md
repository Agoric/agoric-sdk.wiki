# Introduction

Before beginning, you should announce your intent to [join the testnet](https://testnet.agoric.com/).  Also, join the `agoric.testnet.validators` team on [Keybase](https://keybase.io) where you can contact the Agoric team and discuss issues relevant to validators.

## Caveats

The Agoric Testnet is still under active development, and should not be used for production storage of value.  Please wait until our "Mainnet" before doing any transactions outside of research and testing.

Note also that this is a minimal guide and does not cover more advanced topics like [sentry node architecture](https://github.com/bitfishlabs/cosmos-validator-design) and [double-signing protection](https://github.com/tendermint/kms). It is strongly recommended that any parties considering validating do additional research.

# Installing an Agoric Validator

## Prerequisites

You should select an all-purpose server with at least 4 GB of RAM, good connectivity, and a solid state drive with at sufficient disk space. Storage requirements are discussed further in the section below. In addition, you’ll need to open port **26656** to connect to the Agoric peer-to-peer network. As the usage of the blockchain grows, the server requirements may increase as well, so you should have a plan for updating your server as well.

### Storage

The monthly storage requirements for a node are as follows. These are estimated values based on experience but should serve as a good guide:

* A full testnet node grows at the rate of ~5GB/month.

## Install Node.js

The Agoric platform currently uses Node.js (version 11 or higher) to evaluate Javascript smart contracts.  See [Node.js download instructions](https://nodejs.org/en/download/) for details.  In this example, we will be installing Node.js on a fresh install of Ubuntu 18.04:

```sh
# Update ubuntu
sudo apt update
sudo apt upgrade -y

# Download the nodesource PPA
curl https://deb.nodesource.com/setup_12.sh | sudo bash

# Install from nodesource package repository
sudo apt install nodejs=12.*
```

## Install Go

Agoric's Cosmos integration is built using Go and requires Go version 1.13+. In this example, we will be installing Go on a fresh install of Ubuntu 18.04:

```sh
# Install packages necessary to run go
# Install jq for pretty formatting command line outputs
sudo apt install build-essential jq -y

# Install go
wget https://dl.google.com/go/go1.13.4.linux-amd64.tar.gz
sudo tar -xvf go1.13.4.linux-amd64.tar.gz
sudo mv go /usr/local

# Update environment variables to include go
cat <<EOF >>~/.profile
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export GO111MODULE=on
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
EOF
source ~/.profile
```

To verify that Go is installed:

```sh
go version
# Should return go version go1.13.4 linux/amd64
```

## Set up your validator

You will need a Linux box with a recent Node.js (11 or later) and Golang (1.13 or later) installed.  Clone the `agoric-sdk` repository.
```sh
git clone https://github.com/Agoric/agoric-sdk
```

### Testnet Status

CAVEAT: The testnets are prerelease software, intended to be used for testing the Agoric chain, not for production.

| branch | active | software version | genesis | network config |
| --- | --- | --- | --- | --- |
| `testnet-1.16.8` | current [[Testnet]] | unspecified | [genesis.json](https://testnet.agoric.com/genesis.json) | [network-config](https://testnet.agoric.com/network-config) |
| ~~`testnet-1.16.9`~~ | ~~2020-01-29T18:00:00Z~~ | ~~`0.12.0`~~ | ~~[genesis.json](https://testnet.agoric.com/testnet-1.16.9/genesis.json)~~ | ~~[chain.json](https://testnet.agoric.com/testnet-1.16.9/chain.json)~~ |

### To join a given testnet release

1. Check out the proposed or latest `testnet-*` branch (listed above):
```sh
cd agoric-sdk
git fetch
git checkout testnet-1.16.8 # fill out the appropriate release from above
```
2. Follow the instructions in `README.md` to build the release.
3. Additionally, build the Cosmos SDK support.  You will need Golang 1.13 or later.
```sh
cd packages/cosmic-swingset
make
```
4. Symlink the entry points somewhere you can find them.
```sh
sudo ln -sf $PWD/lib/ag-chain-cosmos /usr/local/bin/
```
5. Test that the built software version matches the prescribed software version above.
```sh
ag-chain-cosmos version
```
6. FIXME: Set up your validator.

NOTE: The `--home` flag (or `AG_CHAIN_COSMOS_HOME` environment variable) determines where the chain state is stored.  By default, this is `$HOME/.ag-chain-cosmos/data`.

---
This work, ["Agoric Validator Guide"](https://github.com/Agoric/agoric-sdk/wiki/Validator-Guide), is a derivative of ["Validating Kava Mainnet"](https://medium.com/kava-labs/validating-kava-mainnet-72fa1b6ea579) by [Kevin Davis](https://medium.com/@kevin_35106), used under [CC BY](http://creativecommons.org/licenses/by/4.0/). "Agoric Validator Guide" is licensed under [CC BY](http://creativecommons.org/licenses/by/4.0/) by [Agoric](https://agoric.com/).  It was extensively modified to make relevant to the Agoric Cosmos Chain.