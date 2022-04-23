_context: [\#5062 Install RUN Protocol Preview release in devnet](https://github.com/Agoric/agoric-sdk/issues/5062)_

## Train voters; develop support for the proposal

 - [x] announce in [Agoric discord](https://agoric.com/discord): [Tue 19 Apr to #devnet-announce](https://discord.com/channels/585576150827532298/966004229875564634/966119000272687144)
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

Verify that your ag-solo is up and that you can run `E(home.myAddressNameAdmin).getMyAddress()`.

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

## Vote on our validators

_It may be necessary to become a whale if we don't get sufficient community partipation._

### voting in devnet

_TODO_

### Voting in **stage**

For example (_presuming Ari set you up with `simulationlab` access and the `Makefile` stuff_):

```
CHAIN_ID=agoricstage-22 PROPOSAL_NUM=1 make vote
```

For voting 1 user:
[gov-cosmos-vote.sh](https://github.com/Agoric/agoric-sdk/blob/dc-stage-gov-wip/packages/run-protocol/docs/gov-cosmos-vote.sh)

## Test the results

in the REPL, check `E(E(home.agoricNames).lookup('instance')).getEntries()` and look for...

  - [ ] details TBD.

[21 Apr attempt](https://github.com/Agoric/agoric-sdk/issues/5062#issuecomment-1105776172) showed instances; yay!

![image](https://user-images.githubusercontent.com/150986/164554791-bb5af258-1497-4a5d-9af1-3b148440f05c.png)
