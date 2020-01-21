First, announce your intent to [join the testnet](https://testnet.agoric.com/).

Next, join the `agoric.testnet.validators` team on [Keybase](https://keybase.io).

## Set up your validator

You will need a Linux box with a recent Node.js (11 or later) installed.  Clone the `agoric-sdk` repository.
```sh
git clone https://github.com/Agoric/agoric-sdk
```

### Testnet Status

The latest testnet is `testnet-1.16.8`.  Network configuration is at https://testnet.agoric.com/network-config and Genesis file is at https://testnet.agoric.com/genesis.json

There is currently no proposed new Testnet.

### To join a given testnet release

1. Check out the proposed or latest `testnet-*` tag (listed above):
```sh
cd agoric-sdk
git fetch
git checkout testnet-1.16.8 # fill out the appropriate version
```
2. Follow the instructions in `README.md` to build the branch.
3. Build the Cosmos SDK support.  You will need Golang 1.13 or later.
```sh
cd packages/cosmic-swingset
make
```
4. Symlink the entry points somewhere you can find them.
```sh
sudo ln -sf $PWD/lib/ag-chain-cosmos /usr/local/bin/
```
5. Test that the installed software version matches the version in the [[Testnet]] page.
```sh
ag-chain-cosmos version --long
```
6. FIXME: Set up your validator.
