**Work in Progress**

## Platform: Ubuntu 22.04

These instructions were tested on an Ubuntu 22.04.1 LTS amd64 with with `sudo` and `curl` available.

## Install Node.js and yarn

Install node.js v16. Following [Node.js download instructions](https://nodejs.org/en/download/):

```sh
# Download the nodesource PPA for Node.js
curl https://deb.nodesource.com/setup_16.x | sudo bash

# Install the Yarn package manager
curl -sL https://dl.yarnpkg.com/debian/pubkey.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/yarnkey.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

# Update Ubuntu
sudo apt-get update
sudo apt upgrade -y

# Install Node.js, Yarn, and build tools
# Install jq for formatting of JSON data
sudo apt install nodejs=16.* yarn build-essential jq -y

# verify installation
node --version | grep 16
yarn --version
```

## Install Go

Agoric's Cosmos integration is built using Go and requires Go version 1.17+. In this example, we will be installing Go on the above Ubuntu 20.04 with Node.js installed:

```sh
# First remove any existing old Go installation
sudo rm -rf /usr/local/go

# Download and verify go
curl -L -o /tmp/go1.18.7.linux-amd64.tar.gz https://go.dev/dl/go1.18.7.linux-amd64.tar.gz
sha256sum --check <<EOF
6c967efc22152ce3124fc35cdf50fc686870120c5fd2107234d05d450a6105d8  /tmp/go1.18.7.linux-amd64.tar.gz
EOF

# install
sudo tar -C /usr/local -xzf /tmp/go1.18.7.linux-amd64.tar.gz

# Update environment variables to include go
cat <<'EOF' >>$HOME/.profile
export GOROOT=/usr/local/go
export GOPATH=$HOME/go
export GO111MODULE=on
export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin
EOF
source $HOME/.profile
```

To verify that Go is installed:

```sh
go version
# Should return go version go1.18.x linux/amd64
```

## Install Agoric SDK

We’ll install the Agoric SDK using `git clone`.  For network timelines and the correct `<GIT-BRANCH>` to use, please check the [Network Status section](#Network-Status).

```sh
git clone https://github.com/Agoric/agoric-sdk -b <GIT-BRANCH>
cd agoric-sdk

# Install and build Agoric Javascript packages
yarn install
yarn build

# Install and build Agoric Cosmos SDK support
(cd packages/cosmic-swingset && make)
```

Note that you will need to keep the `agoric-sdk` directory intact when running the validator, as it contains data files necessary for correct operation.

To verify that Agoric Cosmos support has been built, check especially the `version` matches the software version described in the [Network Status section](#Network-Status):

```sh
agd version --long

name: agoriccosmos
server_name: agd
version: <SOFTWARE-VERSION>
commit: <GIT-COMMIT>
build_tags: ""
go: go version go1.15.7 linux/amd64]
```

If the software version does not match, then please check your `$PATH` to ensure the correct `agd` is running.

## Context / Background

 - [Proposal: Launch Inter Protocol MVP and Hardened JavaScript VM \- Governance / Network Upgrades \- Agoric Community Forum](https://community.agoric.com/t/proposal-launch-inter-protocol-mvp-and-hardened-javascript-vm/43)