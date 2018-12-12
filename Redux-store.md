(This page is derived from [this issue](https://github.com/unlock-protocol/unlock/issues/349).)

First of all: the blockchain is the source of truth for Unlock Protocol (that's probably obvious). This means that transactions are the "atomic" unit of data. Each transaction may then include references to other objects.

Secondly it is important that all other objects are immediately created on the front end, without necessarily having been stored (or even been sent) to the backend. This is important to provide immediate feedback to users.

When loading the application, we should "refresh" the state of each transaction and update/build the corresponding objects.

Our application should listen to all changes in transactions and update the layout based on this, not on changes in the objects themselves. Since the transaction include pointers to the objects themselves, when the transaction has been updated, the corresponding objects are changed.

