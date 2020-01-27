First, announce your intent to [join the testnet](https://testnet.agoric.com/).

Next, join the `agoric.testnet.validators` team on [Keybase](https://keybase.io).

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
