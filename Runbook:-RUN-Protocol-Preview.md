_context: [\#5062 Install RUN Protocol Preview release in devnet](https://github.com/Agoric/agoric-sdk/issues/5062)_

## Train voters; develop support for the proposal

 - [x] announce in [Agoric discord](https://agoric.com/discord): [Tue 19 Apr to #devnet-announce](https://discord.com/channels/585576150827532298/966004229875564634/966119000272687144)
 - [x] [voting with keplr notes (with video)](https://github.com/Agoric/documentation/issues/668)
 - [x] [draft proposal title, description](https://github.com/Agoric/agoric-sdk/blob/dc-stage-gov-wip/packages/run-protocol/docs/run-protocol-preview.md)
 - [ ] post to [Agoric commonwealth forum](https://commonwealth.im/agoric)?

## Store contracts on chain; generate proposal to start them

### install agoric-sdk

_what version, exactly?_

currently:

 - [dc-psm-gov-workaround](https://github.com/Agoric/agoric-sdk/tree/dc-psm-gov-workaround)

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

### Get funds

_For local testing, the `Makefile` in `packages/cosmic-swingset` provides enough funds._

Use `!faucet client ...` as usual to provision your account and get some RUN.
Also use `!faucet delegate ...` to get at least 1 BLD.
_In stage, add the `stage arg` as in: `!faucet stage client ADDR`._

The usual 100 RUN is not enough. Use `agd tx bank send ...` from an infrastructure account to send yourself at least 20K RUN.

### Deploy the contracts

This takes several minutes and costs around 20K RUN.

```
cd ../../packages/run-protocol
yarn build  # not necessary, by design, but a worthwhile double-check
```

```sh
yarn deploy:contracts
# ...
# adding @agoric/vats-v0.8.0-n176/src/mintHolder.js 937 ...
# waiting for 67 (~193096B) final additions...
# installing...
# { initial: 0, added: 10, total: 10 }
# { boardId: 'board04719' }
# Done in 602.11s.

# Run again to see that the output is stable.
# It should only take a few seconds this time.
yarn deploy:contracts
# { boardId: 'board04719' }
```

**Save the resulting boardId:**

```
export INSTALL_CACHE=board04719
```

### Get Anchor IBC denom

For example:

```
% agd query bank balances agoric1yumvyl7f5nkalss7w59gs6n3jtqv5gmarudx55 --node http://35.184.159.154:26657 
balances:
- amount: "10000"
  denom: ibc/949E954E05CE9E63E072ABD13A7DAAAB338A1E57FFBC148C50D74451AB5067D1
pagination:
  next_key: null
  total: "0"
```

### Build executable proposal

The first part takes a couple minutes:

```
yarn build:eval:main
...
creating gov-amm-vaults-etc-permit.json
creating gov-amm-vaults-etc.js
You can now run a governance submission command like:
  agd tx gov submit-proposal swingset-core-eval gov-amm-vaults-etc-permit.json gov-amm-vaults-etc.js ...

{ initial: 10, total: 10 }
Done in 133.90s.
```

Then, using the INSTALL_CACHE boardId and IBC denom above:

```
yarn build:eval-permit:psm
...
Done in 0.28s.

export ANCHOR_DENOM=ibc/949E954E05CE9E63E072ABD13A7DAAAB338A1E57FFBC148C50D74451AB5067D1

yarn build:eval-code:psm
...
Done in 0.30s.
```

## Send the governance proposal to the blockchain

_Check NETWORK_CONFIG and such in the Makefile._

```
make submit-proposal
```

### check progress

As often as you like:

```
make gov-q
```

## Vote on our validators

_It may be necessary to become a whale if we don't get sufficient community partipation._

### voting in devnet

_TODO_

### Voting in **stage**

For example (_presuming you have the `Makefile` stuff and relevant access_):

```
CHAIN_ID=agoricstage-22 PROPOSAL_NUM=1 make vote
```

For voting 1 user:
[gov-cosmos-vote.sh](https://github.com/Agoric/agoric-sdk/blob/dc-stage-gov-wip/packages/run-protocol/docs/gov-cosmos-vote.sh)

## Test the results

You should see an **AUSD** wallet in the purse; this is needed by PSM.

in the REPL, check `E(E(home.agoricNames).lookup('instance')).entries()` and look for...

  - [ ] details TBD.

[21 Apr attempt](https://github.com/Agoric/agoric-sdk/issues/5062#issuecomment-1105776172) showed instances; yay!

![image](https://user-images.githubusercontent.com/150986/164554791-bb5af258-1497-4a5d-9af1-3b148440f05c.png)
