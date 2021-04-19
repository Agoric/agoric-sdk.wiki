see:
 - [[Validator Guide for Devnet]] where participation is open to everyone
 - [[Validator Guide for Incentivized Testnet]] where participation is limited

## FAQs

### What does Power Change: 49 -> 0 mean?

Your validator was jailed.

### How do I unjail my validator?

First, ensure your validator is [caught up](Validator-Guide-for-Devnet#catching-up).

Run:

```sh
# Set the chainName value again
chainName=`curl https://testnet.agoric.net/network-config | jq -r .chainName`
# Confirm value: should be something like agoricdev-N
echo $chainName
# Replace <key_name> with the key you created previously
ag-cosmos-helper tx slashing unjail \
  --broadcast-mode=block \
  --from=<your-key-name> \
  --chain-id=$chainName \
  --gas=auto \
  --gas-adjustment=1.4
```


### How do I move my validator to another machine?

To preserve your validator's identity, you must copy the `$HOME/.ag-chain-cosmos` directory to the new machine.  Be sure that your `ag-chain-cosmos` is not running on the old machine.  If it is, you will be slashed for double-signing.

Finally, just start `ag-chain-cosmos` on the new machine.  If your validator has been jailed due to downtime, you may have to [unjail it](#how-do-i-unjail-my-validator).

### How do I recover a key?

You will need your 24-word mnemonic, then run:

#### Most keys

You should try the following:

```sh
ag-cosmos-helper keys add <your-new-key-name> --recover
```

If `ag-cosmos-helper keys list` doesn't show your correct address, and you have been a validator since before `testnet-3`, go on to the next step.

Otherwise, you're done!

#### Generated before `testnet-3`

Only use this method if you are certain you need to recover a key you generated before `testnet-3`.

```sh
ag-cosmos-helper keys add <your-new-key-name> --recover --coin-type=118
```

---
*Disclaimer: This content is provided for informational purposes only, and should not be relied upon as legal, business, investment, or tax advice. You should consult your own advisors as to those matters. References to any securities or digital assets are for illustrative purposes only and do not constitute an investment recommendation or offer to provide investment advisory services. Furthermore, this content is not directed at nor intended for use by any investors or prospective investors, and may not under any circumstances be relied upon when making investment decisions.*
