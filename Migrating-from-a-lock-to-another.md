Sometimes, creators will want to migrate users from a lock of theirs, to another new one. 
It is important to note that migrating is not strictly required. Another approach might be to block purchases on the old lock (TK) and wait for all past keys to expire... while members renew their memberships on the new lock.

There are essentially the following steps:
1. Creating a new lock, and adding it to your application or website (along with the old one at first)
2. `disable` the original lock to ensure you don't miss any recent key purchases while you complete this process.
3. Granting keys to the new lock for free to all members of the old lock
4. `destroy` the original lock.  This will withdraw any funds remaining in that contract and free up storage on the blockchain.  Old keys will no longer be accessible.

Note: it is currently not possible to migrate key metadata from a lock to another one.

### 1. Creating a new lock, and adding it to your application or website (along with the old one at first)

...

### 2. Granting keys to the new lock for free to all members of the old lock

You can get a list of all existing members here: https://app.unlock-protocol.com/members/?locks=<your-original-lock-address>

Call `grantKeys` on the new lock with each address and the expiration date of their key.  This allows you to transfer all the state for a seamless end-user experience.

`grantKeys` accepts arrays of data so that you can typically migrate all your users at once. If you have a very large number of keys to grant you may need to submit multiple transactions.

...

### 3. Expiring and deleting keys on the old lock.

...