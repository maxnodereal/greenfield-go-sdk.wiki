In the previous step, we created a `main.go` file to demonstrate the basic steps to connect to the node and initialize a `Client` to query chain data. Next, let’s use some more functions.

1. Get current chain head:

We can add the following code in `main.go` to query current head of the chain.

```plain
    blockByHeight, err := cli.GetBlockByHeight(ctx,height)
	if err != nil {
		log.Fatalf("unable to get block by height, %v", err)
	}
	log.Printf("Current block height: %d", blockByHeight.GetHeader())
```

  

2. Get Address balance

With a given greenfield wallet address, you can query its balance by calling `GetAccountBalance` function.

```go
balance, err := cli.GetAccountBalance(ctx, account.GetAddress().String())
	if err != nil {
		log.Fatalf("unable to get balance, %v", err)
	}
	log.Printf("%s Current balance: %s", account.GetAddress().String(), balance.String())
```

  

Apart from the basic data queries shown above, there are many more features. Please see the [JSON-RPC API Reference](https://docs.bnbchain.org/greenfield-docs/docs/api-sdk/endpoints) for all Greenfield API definitions.
