Here is a basic documentation on how to interface with the Aergo blockchains using PHP

# Connections

To be able to communicate with the Aergo blockchain we need to specify the host address and the TCP port.

We create an instance object using the `Aergo` class.

Example:

```php
  $aergo = new Aergo('testnet-api.aergo.io:7845');
```

------

# Accounts

If your application will call smart contract functions (not query) or if it will hold and transfer
tokens then it will need an account.

An account is based on a secret+public key pairs. It has an address used to identify the account
and it is generated from the public key.

The account objects are allocated by your application. This is the class:

```php
class Account {
  public $privkey;
  public $pubkey;
  public $address;
  public $nonce;
  public $balance;
  public $storage_root;
  public $is_updated;
}
```


## Private key

The private/secret key is a random 32 byte byte array. It is the first element on the account structure.

Your application is responsible for generating a true random private key, storing it into persistent storage and loading it into the account object.

It is **very important** to to use a very strong source of randomness to generate the private key.

As not any random 32 bytes are valid private keys, we must verify if the generated random bytes are valid:

```php
  do {
      $account->privkey = SecureRandomBytes(32);
  } while ($aergo->CheckPrivateKey($account) == false);
```


## Account state

After loading the private key into the account structure we can fill the remaining fields by requesting
information about the state of the account to the blockchain.

```php
  $result = $aergo->GetAccountState($account);
```

Now you can check the account address, the balance, the nonce and the account's state root.

For details about the history of transactions for a specific account please access the [aergoscan](http://aergoscan.io)

To add balance to a specific account on the testnet please access the [faucet](http://faucet.aergoscan.io)


------

# Transaction Receipts

Transactions are used for value transfers and smart contract execution (call).

A receipt is generated when a transaction is processed by the the blockchain network.

Your application will receive the receipt with this format:

```php
class Receipt {
  public $contractAddress;
  public $status;
  public $ret;
  public $blockNo;
  public $blockHash;
  public $txIndex;
  public $txHash;
  public $gasUsed;
  public $feeUsed;
  public $feeDelegation;
}
```

The received `status` can be:

* `SUCCESS`

    For smart contract calls the result is available in the `ret` field

* `ERROR`

    Failed transfer or smart contract execution. The error message can be found in the `ret` field

The receipt is returned as the function return value on smart contract calls and transfers.


------

# Smart Contracts

Smart contracts are a group of functions stored on the blockchain that can be called by
external applications or users.

Aergo uses Lua as the programming language for these contracts and they support SQL.

You can write a smart contract, publish it on the blockchain and call it from your
application.

There are 2 types of function calls on smart contracts:

Those who `write` to the blockchain are named `calls`

Those who `just read` from the blockchain are named `queries`

Calls are made via blockchain transactions and they consume tokens from the caller account.

Queries are made without transactions and they don't need to be signed by an account. They
do not require payment for the processing.


## Smart Contract Calls

They are used when your application will send data to be processed by and stored into the blockchain.

The application needs to specify the contract address and the smart contract function name. The
arguments to the function call are optional.

The arguments can be passed using a variadic function call.

Here is an example of a call:

```php
$receipt = $aergo->CallSmartContract(
    $account,
    "...",                 // contract_address
    "some_function",       // function
    123, "testing", 2.5);  // arguments
```


## Smart Contract Query

They are used when your application will just read data from the blockchain.

The API are similar to the functions used to smart contract calls.

Here is an example of a query:

```php
$ret = $aergo->QuerySmartContract(
    "...",                 // contract_address
    "some_function",       // function
    123, "testing", 2.5);  // arguments

if ($ret['success']) {
  echo('Result: ' . $ret['result'] . PHP_EOL);
} else {
  echo('Error ' . $ret['code'] . ': ' . $ret['desc'] . PHP_EOL);
}
```


------

# Transfer

Accounts can hold tokens and they can be transferred to other accounts.

Here is an example of a transfer call:

```php
$receipt = $aergo->Transfer(
      $account,  // source account
      '...',     // destination account address
      12.50);    // amount
```

The amount can be in these formats:

* Double
* Integer
* String

Note: the unit of transfer is AERGO
