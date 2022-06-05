## Devnet

Everyone is more than welcome to run a node on devnet. See:

 - [[Validator Guide for Devnet]]
 - [#validators](https://discord.com/channels/585576150827532298/755164695849205942) channel in [agoric discord](https://agoric.com/discord)

**Mainnet validators should have experience operating proof-of-stake nodes sufficient to safeguard security of significant assets.** You are welcome to set up a node to follow the Agoric mainnet, but note that until BLD holders stake 10s of thousands of BLD with your validator, it will not participate in voting nor receive a share of rewards.

## Runbooks

see [[Runbooks]] on Recommended Hardware Baseline, Security Coordination, etc.

## Mainnet Phase 0

**Updates**:
 - [Request 1 BLD](https://github.com/Agoric/validator-profiles/wiki/Request-1-BLD) if you have none
 - [Validator Delegation Program](https://agoric.com/blog/announcements/agoric-validator-program/) announced January 28, 2022

The current phase of Mainnet is Cosmos-SDK-only.  [Future phases](https://agoric.com/blog/announcements/mainnet-phase-0-launch/) include the Agoric JavaScript VM, RUN Protocol, etc.

Most BLD assets are locked under the Cosmos "vesting" contract, but you can still use them to `tx staking create-validator` or `tx staking delegate`.  Just be aware that staking rewards are not yet turned on.

- Block explorer is at https://main.explorer.agoric.net
- Use the `agoric-upgrade-5` git tag of the [Agoric/ag0](https://github.com/Agoric/ag0) chain software.
- Refer to https://main.agoric.net/network-config and https://main.agoric.net/genesis.json
- Stay tuned to
  - [#validators-mainnet-announce](https://discord.com/channels/585576150827532298/938133972859355137)
  - [Agoric commonwealth governance discussion](https://commonwealth.im/agoric)

Note: If you require Ledger (hardware wallet) support with `ag0`, use `--coin-type=118`.

### Phase 0 Testnet

When the Agoric phase 0 testnet is running:

    - Block explorer is at https://testnet.explorer.agoric.net
    - Use the `agoric-upgrade-5` git tag of the [Agoric/ag0](https://github.com/Agoric/ag0) chain software.
    - Refer to https://testnet.agoric.net/network-config and https://testnet.agoric.net/genesis.json

## Incentivized Testnet 2021

_Applications closed 2021-03-18_

For reference:

 - [[Validator Guide for Incentivized Testnet]]

## FAQs

### What does Power Change: 49 -> 0 mean?

Your validator was jailed.  If your validator never signed any blocks be sure to read the next section before trying to unjail.

### How can I verify my validator is properly created?

You can run a [simple check script](https://gist.github.com/michaelfig/2319d0573c0f6bc257de6a97e3d46b3e) to ensure the node on the current machine has a public key that has a `gentx` or `tx create-validator` on the chain.

If this script runs to completion but fails to find your key on-chain, then no amount of unjailing will help you.

You should try to recover the validator node key from the `~/.agoric/config/*_key.json` files that were present when you ran your `gentx` or `tx create-validator` (this is **NOT** the same as the operator key you manage with `ag0` or `agd`).  After that, you can rerun the script, and it should complete successfully.  After that, restart (but don't reset), and unjail your node.

If you can't, you'll have to make a new operator account, transfer tokens to it, and `tx create-validator` again.

### How do I unjail my validator?

First, ensure your validator is [caught up](Validator-Guide-for-Devnet#catching-up).

Run:

```sh
# Set the chainName value again
chainName=`curl https://testnet.agoric.net/network-config | jq -r .chainName`
# Confirm value: should be something like agoricdev-N
echo $chainName
# Replace <key_name> with the key you created previously
agd tx slashing unjail \
  --broadcast-mode=block \
  --from=<your-key-name> \
  --chain-id=$chainName \
  --gas=auto \
  --gas-adjustment=1.4
```


### How do I move my validator to another machine?

To preserve your validator's identity, you must copy the `$HOME/.ag-chain-cosmos` directory to the new machine.  Be sure that your `agd start` is not running on the old machine.  If it is, you will be slashed for double-signing.

Finally, just `agd start` on the new machine.  If your validator has been jailed due to downtime, you may have to [unjail it](#how-do-i-unjail-my-validator).

### How do I recover a key?

You should have your 24-word mnemonic; then run:

#### Most keys

You should try the following:

```sh
agd keys add <your-new-key-name> --recover
```

If `agd keys list` doesn't show your correct address, and you have been a validator since before `testnet-3`, go on to the next step.

Otherwise, you're done!

#### Generated before `testnet-3`

Only use this method if you are certain you need to recover a key you generated before `testnet-3`.

```sh
agd keys add <your-new-key-name> --recover --coin-type=118
```

#### Private key only; no mnemonic recovery phrase

Cosmos-SDK supports only recovery from a mnemonic recovery phrase.

If you have only a private key and you want to import it, see [the keyFmt work-around](https://github.com/Agoric/agoric-sdk/issues/4024#issuecomment-962225321).


---
*Disclaimer: This content is provided for informational purposes only, and should not be relied upon as legal, business, investment, or tax advice. You should consult your own advisors as to those matters. References to any securities or digital assets are for illustrative purposes only and do not constitute an investment recommendation or offer to provide investment advisory services. Furthermore, this content is not directed at nor intended for use by any investors or prospective investors, and may not under any circumstances be relied upon when making investment decisions.*
