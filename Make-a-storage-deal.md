
  

## Introduction

Storing data is one of the most important features of Greenfield. In this section, we’ll walk through the end-to-end process of storing your data on the Greenfield network. We’ll start by importing your data, then make a storage deal with a storage provider, and finally wait for the deal to complete.

  

1. Create a `storage.go` file in your demo project and add the following boilerplate code:

```plain
func main() {

    // initialize account
  	account, err := types.NewAccountFromPrivateKey("test", privateKey)
	log.Println("address info:", account)

	if err != nil {
		log.Fatalf("New account from private key error, %v", err)
	}
 
    //initialize client
	cli, err := client.New(chainId, rpcAddr, client.Option{DefaultAccount: account})
	if err != nil {
		log.Fatalf("unable to new greenfield client, %v", err)
	}
	ctx := context.Background()

	// 1. choose storage provider

    // 2. Create a bucket

    // 3. Upload your data and set a quota

}
```

  

1. Choose your own SP

You can query the list of SP.

```plain
// get storage providers list
	spLists, err := cli.ListStorageProviders(ctx, true)
	if err != nil {
		log.Fatalf("fail to list in service sps")
	}
	//choose the first sp to be the primary SP
	primarySP := spLists[0].GetOperatorAddress()
```

1. Create your bucket

Bucket can be private or public. You can custmize it with options.

*   VISIBILITY\_TYPE\_PUBLIC\_READ
*   VISIBILITY\_TYPE\_PRIVATE

```plain
chargedQuota := uint64(100)
visibility := storageTypes.VISIBILITY_TYPE_PUBLIC_READ
opts := types.CreateBucketOptions{Visibility: visibility, ChargedQuota: chargedQuota}
```

To understand how does `quota` work, read [this](https://docs.bnbchain.org/greenfield-docs/docs/guide/concept/billing-payment#storage-service-fee).

  

4. Upload your object

Objects can also be private or public.

  

Uploading objects is composed of two parts: `create` and `put`.

*   `CreateObject` gets an approval of creating an object and sends createObject txn to Greenfield network.
*   `PutObject` supports the second stage of uploading the object to bucket.

```plain
// create and put object
txnHash, err := cli.CreateObject(ctx, bucketName, objectName, bytes.NewReader(buffer.Bytes()), types.CreateObjectOptions{})

handleErr(err, "CreateObject")

err = cli.PutObject(ctx, bucketName, objectName, int64(buffer.Len()),
		bytes.NewReader(buffer.Bytes()), types.PutObjectOptions{TxnHash: txnHash})
handleErr(err, "PutObject")

log.Printf("object: %s has been uploaded to SP\n", objectName)

waitObjectSeal(cli, bucketName, objectName)
```

The primary SP syncs with secondary SPs to set up the data redundancy, and then it signs a "`Seal`" transaction with the finalized metadata for storage. If the primary SP determines that it doesn't want to store the file due to whatever reason, it can also "SealReject" the request.

  

5. Object management

5.1 Read object

You can call `GetObject` function to download data.

```plain
// get object
	reader, info, err := cli.GetObject(ctx, bucketName, objectName, types.GetObjectOption{})
	handleErr(err, "GetObject")
	log.Printf("get object %s successfully, size %d \n", info.ObjectName, info.Size)
	handleErr(err, "GetObject")
	objectBytes, err := io.ReadAll(reader)
	if !bytes.Equal(objectBytes, buffer.Bytes()) {
		handleErr(errors.New("download content not same"), "GetObject")
	}
```

  

5.2 Update object visibility

You can call `UpdateBucketVisibility` to change bucket visibility

You can call `UpdateObjectVisibility` to change object visibility

```plain
updateBucketTx, err := ccli.UpdateBucketVisibility(s.ClientContext, bucketName,
		storageTypes.VISIBILITY_TYPE_PRIVATE, types.UpdateVisibilityOption{})


```

  

5.3 Delete object

The function `DeleteObject` support deleting objects.

```plain
// delete object
	delTx, err := cli.DeleteObject(ctx, bucketName, objectName, types.DeleteObjectOption{})
	handleErr(err, "DeleteObject")
	_, err = cli.WaitForTx(ctx, delTx)
	if err != nil {
		log.Fatalln("txn fail")
	}
	log.Printf("object: %s has been deleted\n", objectName)
```

  

Congratulations on making it all the way through this tutorial! In this tutorial, we learned the basics of interacting with the Greenfield network using SDK library.