_part of: [[Validator Guide for Incentivized Testnet]]_

**Note Well**: `ag0` and `agd` use the `$HOME/.agoric` directory:

**NOTE**: The https://github.com/Agoric/ag0/tree/Agoric branch should work for generating a `gentx` for the launch of `agorictest-18`.

First, stop your node and copy the contents of `$HOME/.agoric` to keep a backup of it.

```shell
myKey=<your key name (the one you specified with `keys add`) or address (agoric1...)>
myMoniker="<the actual value you want to use as your validator's moniker>"
chainName=agorictest-18

# Stop your node.
systemctl stop ag0

# Keep a backup of your old validator directory.
cp -a ~/.agoric ~/backup-before-$chainName

# Reset your genesis state.
ag0 init --overwrite "$myMoniker"

# This following command solves
# Error: failed to validate account in genesis: account agoric1... does not have a balance in the genesis state
ag0 add-genesis-account $myKey 50000000ubld --keyring-dir=$HOME/.ag-cosmos-helper

# Create the gentx.
# Note, your gentx will be rejected if you use any amount greater than 50000000ubld.
ag0 gentx $myKey 50000000ubld --output-document=gentx.json \
  --chain-id=$chainName \
  --keyring-dir=$HOME/.ag-cosmos-helper \
  --moniker="$myMoniker" \
  --website=<your-node-website> \
  --details=<your-node-details> \
  --commission-rate="0.10" \
  --commission-max-rate="0.20" \
  --commission-max-change-rate="0.01" \
  --min-self-delegation="1"
```

The result should look something like this [sample gentx file](https://gist.github.com/michaelfig/c1976099f28899d0077f2e47dfed04c1). _For reference: [gaia gentx docs](https://github.com/cosmos/gaia/blob/main/docs/validators/validator-setup.md#participate-in-genesis-as-a-validator)._
