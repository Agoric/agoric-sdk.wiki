_context: [\#5062 Install RUN Protocol Preview release in devnet](https://github.com/Agoric/agoric-sdk/issues/5062)_

## Train voters; develop support for the proposal

 - [x] announce in discord
 - [x] [voting with keplr notes (with video)](https://github.com/Agoric/documentation/issues/668)
 - [x] [draft proposal title, description](https://github.com/Agoric/agoric-sdk/blob/dc-stage-gov-wip/packages/run-protocol/docs/run-protocol-preview.md)
 - [ ] post to [Agoric commonwealth forum](https://commonwealth.im/agoric)?

## Store contracts on chain; generate proposal to start them

### install agoric-sdk

_what version, exactly?_

```
git clone ...
yarn
yarn build
```

### start local solo

```sh
cd packages/solo

# NETCONFIG_URL=https://stage.agoric.net/network-config # for practice
NETCONFIG_URL=https://devnet.agoric.net/network-config

export AG_SOLO_BASEDIR=/tmp/stage20  # directory of your choosing

./bin/ag-solo setup --netconfig=${NETCONFIG_URL}
```

### Deploy the contracts

This takes several minutes and costs quite a few RUN. _I think enough RUN is automatically provisioned above._

```sh
cd ../../packages/run-protocol
yarn build  # not necessary, by design, but a worthwhile double-check
yarn deploy
```

## Send the governance proposal to the blockchain

_this prototype from [PR 5165](https://github.com/Agoric/agoric-sdk/pull/5165) needs work:_

```
cd ../cosmic-swingset
make start-committee VOTE_PROPOSAL=1 # salt to taste
make start-runStake VOTE_PROPOSAL=2
make gov-q
```

