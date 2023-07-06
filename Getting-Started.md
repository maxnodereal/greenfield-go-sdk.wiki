# Getting Started with the Greenfield SDK for Go

The Greenfield SDK for Go requires Go 1.19 or later.You can view your current version of Go by running the go version command. For information about installing or upgrading your version of Go, see https://golang.org/doc/install.

# Install the Greenfield SDK for Go
To install the SDK and its dependencies, run the following Go command.

```
$ go get github.com/bnb-chain/greenfield-go-sdk
```

Edit go.mod to replace dependencies

```
replace (
  cosmossdk.io/api => github.com/bnb-chain/greenfield-cosmos-sdk/api v0.0.0-20230425074444-eb5869b05fe9
  cosmossdk.io/math => github.com/bnb-chain/greenfield-cosmos-sdk/math v0.0.0-20230425074444-eb5869b05fe9
  github.com/cometbft/cometbft => github.com/bnb-chain/greenfield-cometbft v0.0.1
  github.com/confio/ics23/go => github.com/cosmos/cosmos-sdk/ics23/go v0.8.0
  github.com/cosmos/cosmos-sdk => github.com/bnb-chain/greenfield-cosmos-sdk v0.2.1 
)
```