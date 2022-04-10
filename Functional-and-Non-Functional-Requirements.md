> From [[Requirements-Analysis]], we need the following set of functional and non-functional requirements:

# Functional Requirements

## `The system` should be able to `manage users` so that `users can be identified` 

* Add user with `First Name` and `Last Name`.

> * **First Name**: `Wesley`
> * **Last Name**: `Crusher`

## `The system` should be able to `manage user wallets` so that `wallets may be associated to users`

* Add a wallet address to an existing user

> * **Wesley Crusher**: `mvd6qFeVkqH6MNAS2Y2cLifbdaX5XUkbZJ`

## `The system` should be able to `manage wallet transactions` so that `transactions can be stored for processing`

* Unique transactions can be added
* Unique transactions can be removed
...

## `The system` should be able to `load transactions from listsinceblock data files` so that they can be processed

> * **DEPENDS** on the wallet management requirement above.
> * Since the data comes from the files, there's no need to implement with bitcoind 

## `The system` should be able to `load transactions from listsinceblock from bitcoind and save transaction files by blockhash` so that we generate more transactions

> * **DEPENDS** on the wallet management requirement above.
> * **BONUS** if implemented from a running bitcoind process

* Save the `since block [blockhash]` described at [[api-listsinceblock]]
  * That is, since would would call the function to load more transactions, we should be able to know the transactions-window limit.

## `The Admin user` should be able to `view the current aggregate list of the counted total deposits by the User` in the System

* [Deposited for Wesley Crusher: count=35 sum=183](https://github.com/marcellodesales/kraken-the-btc-transactions/wiki/Requirements-Analysis#-existing-users-transactions)

## `The Admin user` should be able to `view the current aggregate list of the counted total deposits without reference` in the System

* [Deposited without reference: count=n sum=x.xxxxxxxx](https://github.com/marcellodesales/kraken-the-btc-transactions/wiki/Requirements-Analysis#-unknown-users-transactions)

## `The Admin user` should be able to `view the smallest and largest deposits known` in the System

* [Smallest valid deposit: x.xxxxxxxx](https://github.com/marcellodesales/kraken-the-btc-transactions/wiki/Requirements-Analysis#-filtered-values)
* [Largest valid deposit: x.xxxxxxxx](https://github.com/marcellodesales/kraken-the-btc-transactions/wiki/Requirements-Analysis#-filtered-values)